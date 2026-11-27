# Guia de instalação do Artix Linux (notebook)

Nov 26, 2026 · @Arthur

Um caminho só, do pendrive ao desktop: **UEFI · UKI em `EFI/BOOT/BOOTX64.EFI` (sem bootloader) · OpenRC · NetworkManager · Fish · doas · LUKS2 · zram · Hyprland + Dux Shell (SDDM) · UFW**, tudo na mão pelo terminal. O disco inteiro vai para o Artix (sem dual boot). A ordem importa: o sistema base é testado num boot antes de entrar o desktop.

| O que trocar | Valor neste guia | Como descobrir |
| --- | --- | --- |
| Disco | `/dev/nvme0n1` (partições `p1`, `p2`) | `lsblk`. Se for SATA: `/dev/sda`, partições `sda1`… |
| Microcode | `intel-ucode` | `amd-ucode` se a CPU for AMD (`grep -m1 vendor /proc/cpuinfo`) |
| Usuário | `arthur` | O nome que você quiser |
| Hostname | `artix` | O nome que você quiser |
| Sub-rede da LAN | `192.168.1.0/24` | `ip -4 route` no sistema instalado |

Depois de formatar, o guia só usa os **labels**: `ESP` (FAT32), `CRYPTROOT` (o contêiner LUKS2 da raiz) e `ROOT` (o ext4 dentro dele). Assim, o nome do disco só aparece na seção 2. Não há partição de swap: a swap é em RAM comprimida (zram, com o `zramen`).

**Ao digitar do papel:** um `\` no fim de uma linha de comando significa que o comando continua na linha de baixo (funciona no bash e no Fish). Linhas de arquivos de configuração e URLs que não couberem na página continuam sendo **uma linha só**.

## 1. Antes de sábado

- [ ] Baixar a ISO 2026.11 em [artixlinux.org/download](https://artixlinux.org/download.php), qualquer edição OpenRC, e conferir o checksum
- [ ] Gravar no pendrive (`dd` ou Ventoy no modo grub2)
- [ ] Backup de tudo: o disco será apagado
- [ ] Na UEFI do notebook: Secure Boot **desligado** até a seção 10, que assina a UKI e liga o Secure Boot com chaves próprias
- [ ] Anotar senha do Wi-Fi e ter um plano B (cabo ou celular em USB tethering)
- [ ] Notebook na tomada e este guia aberto no celular

## 2. No live: teclado, rede e disco

Entre como `root` (senha `artix`) num terminal ou TTY.

1. Teclado ABNT2 (só até reiniciar) e confirmar o modo UEFI. O `ls` precisa listar arquivos; se der erro, você bootou em modo legado e deve corrigir isso na UEFI antes de seguir.

```
loadkeys br-abnt2
ls /sys/firmware/efi/efivars
```

2. Rede do live. O live **não** usa o NetworkManager, que só entra no sistema instalado. Na ISO gráfica, use o applet de rede. No terminal, use o `connmanctl`:

```
connmanctl
  agent on
  scan wifi
  services
  connect wifi_XXXX_managed_psk
  quit
ping -c 3 artixlinux.org
```

3. Relógio (sem ele o pacman pode recusar assinaturas):

```
rc-service ntpd start
```

4. Particionar com tabela **GPT**. Confira o disco com `lsblk` antes; isto apaga tudo:

```
lsblk
cfdisk /dev/nvme0n1
```

| Partição | Tamanho | Tipo no cfdisk | Label |
| --- | --- | --- | --- |
| `nvme0n1p1` | 512M | EFI System | `ESP` |
| `nvme0n1p2` | o restante | Linux filesystem | `CRYPTROOT` (LUKS2), com `ROOT` (ext4) dentro |

5. Formatar com labels (daqui em diante só se usa o label):

```
mkfs.fat -F 32 -n ESP /dev/nvme0n1p1
cryptsetup luksFormat --type luks2 --label CRYPTROOT /dev/nvme0n1p2
cryptsetup open /dev/nvme0n1p2 root
mkfs.ext4 -L ROOT /dev/mapper/root
```

**Criptografia da raiz.** O `luksFormat` pede para digitar `YES` em maiúsculas e depois a senha duas vezes. O `open` destrava o contêiner como `/dev/mapper/root`, e o ext4 é criado dentro dele. A ESP fica sem criptografia, porque o firmware precisa ler a UKI. Como o `loadkeys br-abnt2` já está ativo e o hook `keymap` entra antes do `encrypt` na UKI (seção 5), a senha digitada no boot usa o mesmo layout ABNT2 de agora. **Anote a senha**: sem ela, não há como recuperar os dados.

6. Montar, na ordem certa: a raiz primeiro, depois a ESP em `/mnt/boot/efi`:

```
mount /dev/disk/by-label/ROOT /mnt
mount --mkdir /dev/disk/by-label/ESP /mnt/boot/efi
lsblk -f
```

O `lsblk -f` deve mostrar `nvme0n1p2` como `crypto_LUKS` (`CRYPTROOT`), com `root` (`ROOT`, ext4) logo abaixo montado em `/mnt`, e `ESP` em `/mnt/boot/efi`.

## 3. Sistema base, fstab e chroot

Tudo que o primeiro boot precisa vai numa linha só. Não tem `grub`, `efibootmgr`, `connman` nem `dhcpcd`: a UKI dispensa bootloader, e o NetworkManager cuida do DHCP sozinho.

```
basestrap /mnt base openrc elogind-openrc dbus-openrc \
  linux linux-firmware intel-ucode mkinitcpio egummiboot cryptsetup \
  nano fish networkmanager-openrc wpa_supplicant opendoas \
  zramen-openrc artix-keyring autoconf automake binutils bison \
  debugedit esysusers etmpfiles fakeroot file findutils flex gawk \
  gcc gettext grep groff gzip libtool m4 make pacman patch pkgconf \
  sed texinfo which
```

Regra do guia: um pacote `X-openrc` já puxa o `X` como dependência, então só o `-openrc` aparece nas listas.

**Sem `base-devel`, sem `sudo`.** O `base-devel` do Artix (1-2) é um metapacote com 28 dependências, e uma delas é o `sudo`. As duas últimas linhas acima são as outras 27, instaladas avulsas; o `opendoas` entra no lugar do `sudo`. A partir daqui, **nunca** rode `pacman -S base-devel`, porque isso traz o `sudo` de volta. Se algum PKGBUILD ou ferramenta disser que falta o `base-devel`, as ferramentas já estão instaladas: só o metapacote não está. Para conferir se a lista mudou numa versão futura: `pacman -Si base-devel`.

| Pacote | Para quê |
| --- | --- |
| `openrc`, `elogind-openrc` | Init e sessões de usuário (o Hyprland e o SDDM precisam do elogind) |
| `dbus-openrc` | dbus, do qual o NetworkManager depende. Se o nome não for achado: `pacman -Ss dbus` |
| `linux`, `linux-firmware`, `intel-ucode` | Kernel, firmware do Wi-Fi e microcode (ou `amd-ucode`) |
| `mkinitcpio`, `egummiboot` | Geram a UKI na seção 5; o `egummiboot` fornece o stub EFI que o mkinitcpio usa para montar a UKI |
| `cryptsetup` | Destrava a raiz LUKS no boot (usado pelo hook `encrypt`) |
| `networkmanager-openrc`, `wpa_supplicant` | Rede e Wi-Fi no sistema instalado |
| `opendoas` | Substitui o `sudo` (seção 4) |
| `zramen-openrc` | Swap em zram, no lugar de partição de swap (seção 6) |
| `nano`, `fish` | Editor e o shell do usuário |

Se o `basestrap` reclamar de conflito no elogind, rode `basestrap -i /mnt base` para escolher o pacote e depois repita a linha completa.

Gerar o fstab e **conferir** que `ROOT` e `ESP` (em `/boot/efi`) aparecem. Não deve haver linha de swap, porque o zram não passa pelo fstab:

```
fstabgen -U /mnt >> /mnt/etc/fstab
cat /mnt/etc/fstab
```

Entrar no sistema novo. A partir daqui tudo vale para o sistema instalado, com o bash do root:

```
artix-chroot /mnt
```

## 4. Configuração básica (no chroot)

**Fuso e relógio** (o relógio do hardware fica em UTC):

```
ln -sf /usr/share/zoneinfo/America/Sao_Paulo /etc/localtime
hwclock --systohc
```

**Locale.** No `/etc/locale.gen`, descomente `pt_BR.UTF-8 UTF-8` e `en_US.UTF-8 UTF-8`:

```
nano /etc/locale.gen
locale-gen
echo 'LANG=pt_BR.UTF-8' > /etc/locale.conf
```

Se o Fish (no TTY ou no terminal do Hyprland) ficar em inglês, rode `set -Ux LANG pt_BR.UTF-8` uma vez com o seu usuário; o Fish não lê os scripts de perfil do bash.

**Teclado do console** (o `loadkeys` do live não fica gravado). Em `/etc/conf.d/keymaps`, deixe `keymap="br-abnt2"`:

```
nano /etc/conf.d/keymaps
echo 'KEYMAP=br-abnt2' > /etc/vconsole.conf
```

O `vconsole.conf` é lido pelo hook `keymap` do mkinitcpio, para o teclado já vir certo dentro da UKI.

**Hostname.** No OpenRC quem vale é o `/etc/conf.d/hostname`; o `/etc/hostname` fica por compatibilidade:

```
echo 'hostname="artix"' > /etc/conf.d/hostname
echo artix > /etc/hostname
nano /etc/hosts
```

Conteúdo do `/etc/hosts`:

```
127.0.0.1 localhost
::1 localhost
127.0.1.1 artix.localdomain artix
```

**Usuários.** O root fica no bash, o que facilita a recuperação, e o seu usuário já nasce no Fish:

```
passwd
useradd -m -G wheel,video,audio -s /usr/bin/fish arthur
passwd arthur
echo 'permit persist :wheel' > /etc/doas.conf
chown root:root /etc/doas.conf
chmod 0400 /etc/doas.conf
doas -C /etc/doas.conf && echo "config ok"
```

O `permit persist :wheel` libera o grupo `wheel` e lembra a senha por alguns minutos. O `doas.conf` precisa terminar com uma quebra de linha (o `echo` já coloca) e ter dono root com permissão `0400`. Se o `doas -C` acusar erro, corrija antes de sair do chroot: sem `sudo` nem doas funcionando, você só vira root logando direto como root.

**makepkg com doas.** Sem `sudo` instalado, o makepkg cai no `su`. Para ele usar o doas na hora de instalar dependências:

```
mkdir -p /etc/makepkg.conf.d
echo 'PACMAN_AUTH=(doas)' > /etc/makepkg.conf.d/doas.conf
```

Usar o `makepkg.conf.d` evita editar o `/etc/makepkg.conf`, que pode ser sobrescrito ou gerar `.pacnew` nas atualizações do pacman.

## 5. UKI no caminho de fallback do UEFI

O firmware abre `EFI/BOOT/BOOTX64.EFI` sozinho, sem entrada na NVRAM e sem `efibootmgr`. O mkinitcpio junta kernel, initramfs, microcode e linha de comando num arquivo só e grava direto nesse caminho. Não há menu de boot nem imagem fallback: para recuperar o sistema, use o pendrive (seção 9).

O stub EFI (a parte executável da UKI) vem do `egummiboot`, que já entrou no `basestrap`. Sem ele, o `mkinitcpio -P` não consegue gerar o `BOOTX64.EFI`.

1. Linha de comando da raiz criptografada. O `cryptdevice` leva o UUID do **contêiner LUKS** (`CRYPTROOT`, e não o do ext4); o `root` aponta para o dispositivo destravado (rode no bash do root):

```
mkdir -p /etc/cmdline.d
UUID=$(blkid -s UUID -o value /dev/disk/by-label/CRYPTROOT)
echo "cryptdevice=UUID=$UUID:root root=/dev/mapper/root rw" \
  > /etc/cmdline.d/root.conf
cat /etc/cmdline.d/root.conf
```

Se `/dev/disk/by-label/CRYPTROOT` não existir, use `/dev/nvme0n1p2` no `blkid`. O UUID que aparece deve ser o mesmo de `cryptsetup luksUUID /dev/nvme0n1p2`. Opcional: `cryptdevice=UUID=...:root:allow-discards` libera o TRIM no SSD, em troca de vazar quais blocos estão livres.

Os demais parâmetros ficam num segundo arquivo. O mkinitcpio junta todos os `.conf` de `/etc/cmdline.d` numa linha só:

```
echo 'lsm=landlock,lockdown,yama,integrity,bpf lockdown=integrity' \
  'zswap.enable=0 quiet loglevel=3' > /etc/cmdline.d/kernel.conf
cat /etc/cmdline.d/*.conf
```

| Parâmetro | Efeito |
| --- | --- |
| `lsm=landlock,lockdown,yama,integrity,bpf` | Sobrescreve a lista de LSMs do kernel: a padrão, sem o `apparmor` (para configurar depois) |
| `lockdown=integrity` | Impede alterações no kernel em execução, como módulos sem assinatura, `/dev/mem` e kexec sem assinatura |
| `zswap.enable=0` | Desliga o zswap, que só duplicaria o trabalho do zram |
| `quiet loglevel=3` | No boot, mostra só mensagens de erro do kernel |

O `lockdown=integrity` só funciona porque `lockdown` está na lista do `lsm=`. Com ele, módulos de fora da árvore do kernel que não são assinados (DKMS, como `nvidia-dkms` ou `virtualbox-host-dkms`) **não carregam**; os módulos do pacote `linux` são assinados e carregam normalmente.

2. Microcode pelo hook. O mkinitcpio atual inclui o microcode com o hook `microcode`, e não com `ALL_microcode` no preset; usar os dois duplica. Confira se a linha de HOOKS tem `microcode` e `keymap`:

```
grep '^HOOKS' /etc/mkinitcpio.conf
```

Com a raiz criptografada, a linha precisa ter o hook `encrypt` entre `block` e `filesystems`. A ordem esperada é:

```
HOOKS=(base udev autodetect microcode modconf kms
       keyboard keymap consolefont block encrypt filesystems fsck)
```

O `mkinitcpio.conf` é lido como script bash, então a lista entre parênteses pode ocupar duas linhas assim mesmo.

Edite com `nano /etc/mkinitcpio.conf` até ficar assim. O `keyboard` e o `keymap` precisam vir **antes** do `encrypt`, senão o teclado não funciona (ou fica em US) na hora de digitar a senha. O Artix não tem systemd, então o hook é o `encrypt`, e não o `sd-encrypt`.

3. Preset. Substitua todo o conteúdo de `/etc/mkinitcpio.d/linux.preset` por:

```
ALL_kver="/boot/vmlinuz-linux"

PRESETS=('default')

default_uki="/boot/efi/EFI/BOOT/BOOTX64.EFI"
```

4. Gerar, conferir e limpar as initramfs soltas, que não serão mais usadas:

```
mkdir -p /boot/efi/EFI/BOOT
mkinitcpio -P
ls -l /boot/efi/EFI/BOOT
rm -f /boot/initramfs-linux*.img
```

O `BOOTX64.EFI` precisa aparecer, com algumas dezenas de MB. A cada atualização do kernel o hook do pacman roda `mkinitcpio -P` de novo, e por isso a ESP tem de estar sempre montada em `/boot/efi` (o fstab cuida disso).

## 6. Serviços do OpenRC

No OpenRC, todo serviço é habilitado com `rc-update add <serviço> <runlevel>`. **Sempre informe o runlevel**: sem ele o OpenRC usa o runlevel atual, e dentro do chroot não existe um runlevel atual confiável. No OpenRC isso funciona dentro do chroot, porque o `rc-update` só cria links em `/etc/runlevels`.

| Runlevel | Quando roda | O que você coloca nele |
| --- | --- | --- |
| `sysinit` | Início do boot (dispositivos) | Nada: o Artix já configura (`udev` etc.) |
| `boot` | Antes do sistema ficar utilizável | `elogind` |
| `default` | Boot normal | `dbus`, `NetworkManager`, `zramen`, `local`, `localmount`, `netmount`; depois `sddm`, `power-profiles-daemon`, `bluetoothd` (seção 7) e `ufw` (seção 8). O áudio fica fora: são serviços do usuário (seção 7) |

No chroot:

```
rc-update add elogind boot
rc-update add dbus default
rc-update add NetworkManager default
rc-update add zramen default
rc-update add local default
rc-update add localmount default
rc-update add netmount default
rc-update show -v | \
  grep -E 'elogind|dbus|NetworkManager|zramen|local|netmount'
```

Sobre o `elogind`: o [wiki do Artix](https://wiki.artixlinux.org/Main/Elogind) diz que, no OpenRC, ele e o dbus sobem sob demanda e normalmente nem precisam ser habilitados; se não subirem, o lugar do elogind é o runlevel `boot`. O `rc-update add elogind boot` acima é esse caso garantido de antemão e não atrapalha. O `dbus` em `default` é o que o guia de migração do Artix usa.

**zram.** O `zramen` cria o dispositivo de swap comprimida em RAM a cada boot. Depois do primeiro boot, confira com `swapon --show`: deve aparecer `/dev/zram0`. O tamanho e o algoritmo são configuráveis pelo próprio zramen; os padrões já servem para começar.

**Ajustes de memória para o zram (sysctl).** Com a swap em RAM comprimida, vale ler da swap uma página por vez e deixar o kernel usar a swap com mais vontade:

```
printf 'vm.page-cluster = 0\nvm.swappiness = 150\n' \
  > /etc/sysctl.d/99-zram.conf
cat /etc/sysctl.d/99-zram.conf
rc-update show -v | grep sysctl
```

No OpenRC, quem aplica o `/etc/sysctl.d` no boot é o serviço `sysctl`. Se o `grep` não mostrá-lo num runlevel, habilite com `rc-update add sysctl boot`.

O `local`, o `localmount` e o `netmount` estão no `default` porque, segundo o fórum do Artix, o OpenRC 0.62.2 passou a exigir isso: sem eles o boot pode ficar no runlevel `nonetwork` e a rede não sobe. Se algum já estiver no `boot`, não tem problema.

Nada de connman, dhcpcd ou serviços `net.*`: dois gerenciadores de rede brigam pela placa.

## 7. Primeiro boot, Hyprland e Dux Shell

Antes de sair do chroot, passe pela checklist da seção 9. Depois:

```
exit
umount -R /mnt
reboot
```

Tire o pendrive quando a tela apagar. Não há menu de boot: o notebook pede a senha do LUKS (já em ABNT2) e depois cai no login do TTY.

**Testar o sistema base.** Entre com `arthur` (o prompt já é o Fish), conecte à rede e atualize:

```
nmtui
ping -c 3 artixlinux.org
doas pacman -Syu
```

No `nmtui`, escolha “Activate a connection”. Pelo terminal, a alternativa é `nmcli --ask device wifi connect "SSID"`.

**Repositório pessoal ([Artix-Extra-Packages](https://github.com/arthurcelestinoe/Artix-Extra-Packages)).** Adicione-o depois que a rede e o `doas` funcionarem e antes do desktop, para os pacotes dele já estarem disponíveis dali em diante.

1. Importar a chave e assiná-la localmente:

```
curl -sL https://raw.githubusercontent.com/arthurcelestinoe/Artix-Extra-Packages/master/keys/artix-extra-unofficial.asc \
  | doas pacman-key --add -
doas pacman-key --lsign-key BD87D7B0AADAA10656F9D04A8C8EF2FAA136031C
```

2. No **fim** do `/etc/pacman.conf` (`doas nano /etc/pacman.conf`), acrescente:

```
[artix-extra-unofficial]
SigLevel = Required
Server = https://github.com/arthurcelestinoe/Artix-Extra-Packages/releases/download/repo
```

3. Sincronizar e instalar normalmente. Para pacotes com serviço, instale só o -openrc dele (que puxa o pacote principal) e habilite com o runlevel (seção 6):

```
doas pacman -Syu
doas pacman -S <pacote>-openrc
```

Use `-Syu`, e não `-Sy` sozinho: sincronizar sem atualizar e depois instalar é uma atualização parcial, que o Arch e o Artix não suportam.

Para conferir: `pacman -Sl artix-extra-unofficial` lista o que o repositório oferece. Se o `pacman -Syu` reclamar de assinatura, a chave não foi assinada: repita o passo 1.

**yay (AUR helper).** Instale pelo seu repositório, não pelo `yay-bin` do AUR. O binário do AUR é compilado contra as libs do Arch, que às vezes ficam temporariamente à frente ou atrás das do Artix e geram conflito. O `git` entra junto porque o yay o usa para baixar os PKGBUILDs; as ferramentas de compilação (`gcc`, `make`, `fakeroot`…) já vieram avulsas no `basestrap`.

```
doas pacman -S yay git
yay --sudo doas --save
```

O yay usa `sudo` por padrão. O `--sudo doas --save` grava o doas na config dele (`~/.config/yay/config.json`), e só precisa ser feito uma vez.

**Desktop: Hyprland + Dux Shell com SDDM.** Só instale depois que a rede, o `doas` e o repositório pessoal estiverem funcionando. O Hyprland vem dos repositórios do Artix; `dux-shell` e `dux-gop` vêm do `artix-extra-unofficial`.

```
doas pacman -S hyprland xdg-desktop-portal-hyprland \
  xdg-desktop-portal-cosmic qt6-wayland qt6ct breeze kitty \
  sddm-openrc power-profiles-daemon-openrc \
  pipewire-openrc pipewire-pulse-openrc wireplumber-openrc \
  bluez-openrc bluez-utils \
  kdeconnect dux-shell dux-gop matugen
doas rc-update add power-profiles-daemon default
doas rc-service power-profiles-daemon start
doas rc-update add bluetoothd default
doas rc-service bluetoothd start
doas rc-update add sddm default
doas rc-service sddm start
```

Se o `rc-update` disser que o `bluetoothd` não existe, veja o nome do script com `ls /etc/init.d | grep blue`: em versões antigas do pacote ele se chamava `bluetooth`. Para testar: `bluetoothctl show` deve listar o controlador; se aparecer “No default controller available”, confira com `rfkill list bluetooth` se ele não está bloqueado.

| Pacote | Para quê |
| --- | --- |
| `hyprland`, `xdg-desktop-portal-hyprland` | Compositor e portal principal (compartilhamento de tela, atalhos globais) |
| `xdg-desktop-portal-cosmic` | Seletor de arquivos: o portal do Hyprland não implementa o FileChooser (veja abaixo) |
| `qt6-wayland` | Apps Qt (inclusive o KDE Connect) rodando nativos no Wayland |
| `kitty` | Terminal padrão da config inicial do Hyprland |
| `sddm-openrc` | Tela de login |
| `power-profiles-daemon-openrc` | Perfis de energia que o Dux altera pelo painel |
| `pipewire-openrc`, `pipewire-pulse-openrc`, `wireplumber-openrc` | Áudio, como serviços do usuário (veja abaixo) |
| `kdeconnect` | Fora do Plasma ele não vem junto: instale avulso |
| `dux-shell`, `dux-gop` | O shell; o `dux-gop` é o monitor de sistema (estilo btop) de que os applets de processos, CPU, GPU e RAM dependem |
| `matugen` | Gerador de paleta de cores a partir do papel de parede, do seu repositório |
| `qt6ct`, `breeze` | Configurador de aparência dos apps Qt e o estilo Breeze para eles (veja abaixo) |
| `bluez-openrc`, `bluez-utils` | Bluetooth (o serviço `bluetoothd`) e o `bluetoothctl` |

Na tela do SDDM, escolha a sessão **Hyprland**. Não rode o Hyprland com `doas`.

**Pacotes do AUR (pelo yay).** Depois que o SDDM estiver instalado e funcionando:

```
yay -S sddm-silent-theme
```

**Lembrete: trocar a config do tema Silent para a `ken`.** Em `/usr/share/sddm/themes/silent/metadata.desktop`, **comente** a linha `ConfigFile=configs/default.conf` e **descomente** a linha `# ConfigFile=configs/ken.conf`. Pode ser com `doas nano`, ou num comando só:

```
doas sed -i 's|^ConfigFile=configs/default.conf|# &|' \
  /usr/share/sddm/themes/silent/metadata.desktop
doas sed -i 's|^# \(ConfigFile=configs/ken.conf\)|\1|' \
  /usr/share/sddm/themes/silent/metadata.desktop
grep ConfigFile /usr/share/sddm/themes/silent/metadata.desktop
```

O `grep` deve mostrar a `ken.conf` sem `#` e a `default.conf` com `#`. Como o arquivo fica em `/usr/share`, **cada atualização do pacote pode desfazer a troca**: depois de um `yay -Syu` que atualize o tema, repita o comando. Para o SDDM usar o tema, ele precisa estar selecionado na config do SDDM (`[Theme]` com `Current=silent` num arquivo em `/etc/sddm.conf.d/`); confira no README do pacote se a instalação já faz isso.

**Portais: Hyprland para tudo, COSMIC para escolher arquivos.** Com dois portais instalados, diga qual atende o quê. Como seu usuário, sem `doas`, crie `~/.config/xdg-desktop-portal/hyprland-portals.conf` (`mkdir -p ~/.config/xdg-desktop-portal` e `nano` no arquivo) com:

```
[preferred]
default=hyprland;cosmic
org.freedesktop.impl.portal.FileChooser=cosmic
```

O arquivo vale na próxima sessão: saia e entre de novo no Hyprland. Para testar, use “Abrir arquivo” em um app Flatpak (apps instalados pelo pacman só usam o portal se estiverem configurados para isso).

**Configurar o Hyprland pelo Dux.** No primeiro login, com o seu usuário e sem `doas`, rode:

```
dms setup
```

Ele escreve o `~/.config/hypr/hyprland.lua`, inclusive o início automático do Dux Shell, então não é preciso editar a config na mão. Depois, confira duas coisas:

- **Teclado ABNT2:** o Hyprland ignora o `vconsole.conf` e o locale. Se o layout não vier como `br` depois do `dms setup`, ajuste no `hyprland.lua`.
- **KDE Connect:** veja se o daemon está rodando com `pgrep -a kdeconnectd`. Se não estiver, coloque `kdeconnectd` no autostart do `hyprland.lua`. Sem o daemon, as regras do UFW (seção 8) não têm o que liberar.

Para testar os applets de monitoramento, abra o `dux-gop` num terminal: se ele funcionar, os applets do Dux têm de onde tirar os dados.

**Aparência dos apps Qt (qt6ct + Breeze).** Para o qt6ct controlar os apps Qt, a sessão do Hyprland precisa exportar `QT_QPA_PLATFORMTHEME=qt6ct`. Depois do `dms setup`, veja como a variável está no `hyprland.lua`:

```
grep -n QT_QPA_PLATFORMTHEME ~/.config/hypr/hyprland.lua
```

Se ela aparecer com outro valor, troque o valor para `qt6ct` na mesma linha, mantendo a sintaxe que o `dms setup` usou. Se não aparecer, acrescente a variável no mesmo formato das outras variáveis de ambiente do arquivo. Saia e entre de novo no Hyprland, abra o `qt6ct` e escolha o estilo **Breeze** na aba de aparência. Para conferir num terminal da sessão: `echo $QT_QPA_PLATFORMTHEME` deve mostrar `qt6ct`.

Se o `dms setup` for rodado de novo, ele pode reescrever o `hyprland.lua`: confira a variável depois.

**Áudio: serviços do usuário.** No Artix, PipeWire, pipewire-pulse e WirePlumber rodam como **serviços do usuário** do OpenRC, e não no runlevel do sistema. Por isso:

- só dá para habilitá-los **depois do primeiro login** com o `arthur` (no Hyprland ou no TTY);
- rode os comandos **sem `doas`**, como `arthur`. Com `doas` ou como root, o OpenRC tenta colocar os serviços no runlevel de usuário do root e dá erro.

```
rc-update --user add pipewire default
rc-update --user add pipewire-pulse default
rc-update --user add wireplumber default
rc-service --user pipewire start
rc-service --user pipewire-pulse start
rc-service --user wireplumber start
rc-status --user
```

O `rc-status --user` deve mostrar os três como `started`. Nos próximos logins eles sobem sozinhos. Se der erro dizendo que o serviço não existe, confira se os pacotes `*-openrc` foram instalados.

**Aplicativos.** Instale depois que o Hyprland e o Dux estiverem funcionando. Todos vêm dos repositórios do Artix, exceto o `harmony-music`, que vem do `artix-extra-unofficial`:

```
doas pacman -S fastfetch firefox dolphin kate ark kcalc dragon \
  gwenview okular partitionmanager harmony-music \
  kservice kio-admin kio-extras
```

| Pacote | O que é |
| --- | --- |
| `fastfetch` | Resumo do sistema no terminal |
| `firefox` | Navegador |
| `dolphin` | Gerenciador de arquivos |
| `kate` | Editor de texto |
| `ark` | Compactador e descompactador |
| `kcalc` | Calculadora |
| `dragon` | Dragon Player (o pacote se chama `dragon`) |
| `gwenview` | Visualizador de imagens |
| `okular` | Leitor de PDF e documentos |
| `partitionmanager` | KDE Partition Manager |
| `harmony-music` | Player de música, do seu repositório |
| `kservice` | Cadastro de apps e tipos de arquivo dos apps KDE (traz o `kbuildsycoca6`) |
| `kio-admin` | “Abrir como administrador” no Dolphin, via polkit |
| `kio-extras` | Miniaturas e protocolos extras no Dolphin (sugestão minha) |

**“Abrir com” dos apps KDE fora do Plasma.** O `kbuildsycoca6` só lê o menu de aplicativos; quem fornece o `plasma-applications.menu` é o `plasma-workspace`, que não será instalado. Sem esse arquivo, o `kbuildsycoca6` reclama que não acha o `applications.menu` e o “Abrir com” do Dolphin fica vazio. A solução é um menu mínimo que inclui todos os apps.

1. Criar `/etc/xdg/menus/applications.menu` (`doas mkdir -p /etc/xdg/menus` e `doas nano /etc/xdg/menus/applications.menu`) com:

```xml
<!DOCTYPE Menu PUBLIC "-//freedesktop//DTD Menu 1.0//EN"
 "http://www.freedesktop.org/standards/menu-spec/1.0/menu.dtd">
<Menu>
  <Name>Applications</Name>
  <DefaultAppDirs/>
  <DefaultDirectoryDirs/>
  <Include><All/></Include>
</Menu>
```

2. Reconstruir o cache, com o seu usuário (sem `doas`), e testar o “Abrir com” no Dolphin:

```
kbuildsycoca6 --noincremental
```

3. Para o cache acompanhar apps instalados depois, coloque o mesmo comando no início da sessão, no `hyprland.lua`:

```
hl.on("hyprland.start", function()
  hl.exec_cmd("kbuildsycoca6 --noincremental")
end)
```

Como o arquivo se chama `applications.menu`, não precisa de link simbólico nem de `XDG_MENU_PREFIX`. Ele fica fora do controle do pacman: se quiser rastreá-lo e reaproveitá-lo em outras máquinas, empacote-o no `artix-extra-unofficial` (por exemplo, `kde-applications-menu`). Este menu mínimo ainda não foi testado: se o `kbuildsycoca6` reclamar dele, a saída do comando mostra o erro.

O `partitionmanager` e o kio-admin pedem a senha por um agente de polkit. Se ele abrir sem pedir senha e não enxergar os discos, falta o agente na sessão: confira se o Dux traz um.

**Conferir os ajustes do kernel e da memória.** Depois do primeiro boot:

```
cat /proc/cmdline
cat /sys/kernel/security/lsm
cat /sys/kernel/security/lockdown
cat /sys/module/zswap/parameters/enabled
sysctl vm.swappiness vm.page-cluster
swapon --show
lsblk -f
```

| Comando | Esperado |
| --- | --- |
| `/proc/cmdline` | `cryptdevice=...`, `root=/dev/mapper/root`, `lsm=...`, `lockdown=integrity`, `zswap.enable=0`, `quiet loglevel=3` |
| `security/lsm` | A lista sem `apparmor` |
| `security/lockdown` | `none [integrity] confidentiality` |
| `zswap/parameters/enabled` | `N` |
| `sysctl` | `vm.swappiness = 150` e `vm.page-cluster = 0` |
| `swapon --show` | `/dev/zram0` |
| `lsblk -f` | `nvme0n1p2` como `crypto_LUKS`, com `root` (ext4) montado em `/` |

## 8. UFW com KDE Connect só na rede local

Isto fica para depois do primeiro boot, porque no chroot o `ufw enable` atuaria sobre o kernel do live. A regra: tudo que chega é bloqueado, exceto o KDE Connect vindo da sua LAN. O KDE Connect usa as portas 1714 a 1764 em TCP **e** UDP.

1. Instalar o UFW e o script do OpenRC:

```
doas pacman -S ufw-openrc
```

2. Descobrir a sub-rede. A linha que não começa com `default` mostra algo como `192.168.1.0/24 dev wlan0`:

```
ip -4 route
```

3. Política e regras, trocando `192.168.1.0/24` pela sua sub-rede:

```
doas ufw default deny incoming
doas ufw default allow outgoing
doas ufw allow proto tcp from 192.168.1.0/24 to any port 1714:1764 \
  comment 'KDE Connect LAN'
doas ufw allow proto udp from 192.168.1.0/24 to any port 1714:1764 \
  comment 'KDE Connect LAN'
```

4. Ativar agora e no boot:

```
doas ufw enable
doas rc-update add ufw default
doas ufw status numbered
```

O `status` deve mostrar as duas regras `ALLOW IN` vindas só da sua sub-rede. Fora dela (outra casa, Wi-Fi público), o KDE Connect fica bloqueado, que é o objetivo. Se você usa mais de uma rede de confiança, repita as duas regras para cada faixa.

Se o celular não achar o notebook, libere também o mDNS, só na LAN, com `doas ufw allow proto udp from 192.168.1.0/24 to any port 5353`. Outra opção é parear informando o IP do notebook no app do celular.

## 9. Checklist antes do `exit` do chroot

- [ ] `cat /etc/fstab` mostra ROOT e ESP em `/boot/efi`, sem linha de swap
- [ ] `cat /etc/cmdline.d/*.conf` mostra `cryptdevice=UUID=<UUID do CRYPTROOT>:root root=/dev/mapper/root` e a linha com `lsm=`, `lockdown=integrity`, `zswap.enable=0` e `loglevel=3`; HOOKS com `keymap` antes de `encrypt`; `/etc/sysctl.d/99-zram.conf` criado
- [ ] HOOKS com `microcode` e `keymap`, e preset só com `default_uki`
- [ ] `ls -l /boot/efi/EFI/BOOT` mostra o `BOOTX64.EFI`
- [ ] Senha do root **e** do `arthur` definidas, `arthur` no grupo `wheel`, `doas -C /etc/doas.conf` sem erro e `PACMAN_AUTH=(doas)` em `/etc/makepkg.conf.d/doas.conf`; `pacman -Q sudo` deve dizer que o pacote não está instalado
- [ ] Shell do `arthur` é o Fish (`grep arthur /etc/passwd` termina em `/usr/bin/fish`)
- [ ] `locale-gen` rodado, `/etc/conf.d/keymaps` e `/etc/vconsole.conf` com `br-abnt2`
- [ ] `/etc/conf.d/hostname` e `/etc/hosts` preenchidos
- [ ] `rc-update show -v` mostra `elogind` em `boot` e `dbus`, `NetworkManager`, zramen, `local`, `localmount` e `netmount` em `default`
- [ ] Nenhum outro gerenciador de rede instalado ou habilitado
- [ ] Secure Boot desligado na UEFI (ele só é ligado na seção 10)

## Se algo falhar

| Sintoma | O que verificar |
| --- | --- |
| Pendrive não bota | Secure Boot desligado; no Ventoy, modo grub2; regravar com `dd` |
| `ls /sys/firmware/efi/efivars` dá erro no live | Bootou em modo legado/CSM; desative o CSM na UEFI |
| Reboot volta para a UEFI ou não acha sistema | `BOOTX64.EFI` existe na ESP? A ESP estava montada no `mkinitcpio -P`? Secure Boot desligado? |
| Kernel panic ou “cannot find root device” | Se não pediu senha: falta o hook `encrypt` ou o `mkinitcpio -P` não foi rodado depois de editar. Se pediu e mesmo assim não achou a raiz: o UUID do `cryptdevice` não é o do `CRYPTROOT`. Corrija pela recuperação abaixo e rode `mkinitcpio -P` |
| Sem rede no primeiro boot | `rc-status` mostra `dbus` e `NetworkManager` rodando? `doas rc-service NetworkManager start -v` mostra o erro? Boot preso em `nonetwork` (seção 6)? |
| `basestrap` não acha um pacote | Confira o nome com `pacman -Ss <nome>` no live (ex.: `dbus-openrc`) |
| SDDM não abre | `doas rc-service sddm start -v`; `elogind` está em `boot`? |
| KDE Connect não pareia | Sub-rede certa nas regras (`doas ufw status`)? Libere o mDNS (seção 8) |

**Voltar ao sistema para consertar:** boote o pendrive e rode:

```
loadkeys br-abnt2
cryptsetup open /dev/disk/by-label/CRYPTROOT root
mount /dev/mapper/root /mnt
mount /dev/disk/by-label/ESP /mnt/boot/efi
artix-chroot /mnt
```

## 10. Secure Boot com chaves próprias

Faça esta seção **por último**, só quando o sistema inteiro (boot, LUKS, rede, Hyprland, Dux) estiver funcionando. Ela assina a UKI com chaves geradas por você, para o firmware só carregar o `BOOTX64.EFI` que você assinou. Como a linha de comando do kernel está dentro da UKI, ninguém consegue alterá-la no boot sem quebrar a assinatura. O `sbctl` vem do repositório `world` do Artix.

1. Instalar:

```
doas pacman -S sbctl
```

2. Colocar o firmware em **Setup Mode**. Reinicie, entre na UEFI do notebook, mantenha o Secure Boot desligado e apague as chaves de fábrica (o nome muda de fabricante para fabricante: “Reset to Setup Mode”, “Clear Secure Boot keys”, “Delete all keys”). Volte ao sistema e confira:

```
doas sbctl status
```

O `Setup Mode` precisa aparecer como `Enabled`. Se não aparecer, as chaves de fábrica ainda estão lá e o `enroll-keys` vai falhar.

3. Criar e cadastrar as suas chaves:

```
doas sbctl create-keys
doas sbctl enroll-keys -m
```

O `-m` cadastra também as chaves da Microsoft junto com as suas. Em notebook isso é o mais seguro: firmwares de GPU, de Wi-Fi e as atualizações de firmware costumam ser assinados por elas, e sem elas o notebook pode não dar vídeo no boot. Cadastrar **só** as suas chaves (sem `-m`) é possível, mas só se você tiver certeza de que nada no seu hardware depende delas.

4. Assinar a UKI e conferir:

```
doas sbctl sign -s /boot/efi/EFI/BOOT/BOOTX64.EFI
doas sbctl verify
```

O `-s` registra o arquivo no banco do sbctl. A cada `mkinitcpio -P` (inclusive nas atualizações do kernel), o post hook que o pacote `sbctl` instala para o mkinitcpio assina a UKI nova automaticamente. As chaves ficam em `/var/lib/sbctl`, dentro da raiz criptografada.

5. Ligar o Secure Boot. Reinicie, entre na UEFI, ative o Secure Boot e defina uma **senha de administrador do firmware**, porque sem ela qualquer pessoa desliga o Secure Boot pelo setup. Ao voltar:

```
doas sbctl status
cat /sys/kernel/security/lockdown
```

O `sbctl status` deve mostrar `Secure Boot: Enabled` e `Setup Mode: Disabled`, e o lockdown continua em `[integrity]`.

**Depois da primeira atualização do kernel,** rode `doas sbctl verify` antes de reiniciar. Se o `BOOTX64.EFI` aparecer como não assinado, assine de novo com `doas sbctl sign -s /boot/efi/EFI/BOOT/BOOTX64.EFI`. Se o notebook se recusar a bootar, desligue o Secure Boot na UEFI, entre no sistema e assine de novo.

## Fontes

- [Wiki do Artix: Installation](https://wiki.artixlinux.org/Main/Installation)
- [Wiki do Artix: OpenRC](https://wiki.artixlinux.org/Main/OpenRC)
- [Wiki do Artix: Firewall](https://wiki.artixlinux.org/Site/Firewall) (UFW no OpenRC)
- [Pacote base-devel do Artix](https://packages.artixlinux.org/packages/system/any/base-devel/) (lista de dependências)
- [Pacote egummiboot do Artix](https://packages.artixlinux.org/packages/system/x86_64/egummiboot/)
- [Pacote zramen-openrc do Artix](https://packages.artixlinux.org/packages/galaxy/any/zramen-openrc)
- [Pacote sbctl do Artix](https://packages.artixlinux.org/packages/world/x86_64/sbctl)
- [Arch Wiki: Unified kernel image](https://wiki.archlinux.org/title/Unified_kernel_image) (UKI no caminho de fallback, `/etc/cmdline.d`)
- [Arch Wiki: Secure Boot com sbctl](https://wiki.archlinux.org/title/Sbctl)
- [Arch Wiki: doas](https://wiki.archlinux.org/title/Doas)
- [makepkg.conf(5)](https://man.archlinux.org/man/makepkg.conf.5.en.html) (`PACMAN_AUTH`)
- [Fórum do Artix: NetworkManager no OpenRC](https://forum.artixlinux.org/index.php/topic,5412.0.html)
- [Fórum do Artix: OpenRC 0.62.2 e local/localmount/netmount](https://forum.artixlinux.org/index.php?msg=48546)
- [Fórum do Artix: PipeWire como serviço de usuário](https://forum.artixlinux.org/index.php?msg=49385)
- [KDE UserBase: KDE Connect](https://userbase.kde.org/Translations:KDEConnect/108/en) (portas 1714–1764)
- [Hyprland Wiki: Master Tutorial](https://wiki.hypr.land/Getting-Started/Master-Tutorial/)
- [Artix-Extra-Packages](https://github.com/arthurcelestinoe/Artix-Extra-Packages)
