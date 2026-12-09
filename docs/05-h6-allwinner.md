# 05 — TV Box Allwinner H6

## Visão Geral

A família Allwinner H6 (Sunxi `sun50i-h6`) **não segue o caminho deste
repositório**. Nos RK322x, você instala um Armbian genérico, roda os scripts e
monta o Access Point à mão. No H6, não existe Armbian pronto provado em campo:
o caminho validado é a imagem do [chonOS](https://os.chon.group) já construída,
gravada no cartão, com o Wi-Fi identificado e compilado **no primeiro boot**.

Consequência prática: os scripts `01-install-wifi-driver.sh` e `02-setup-ap.sh`
**não** se aplicam ao H6. Este documento descreve o que a imagem faz por dentro,
o que esperar no primeiro boot e como diagnosticar quando o Wi-Fi não sobe.

---

## Modelos e Chips Wi-Fi

| Modelo | SoC | Wi-Fi observado | Situação |
|---|---|---|---|
| H10 | Allwinner H6 (ARMv8) | SSV6006C0 — SDIO `0x3030:0x3030` | validado em campo |
| TX8 | Allwinner H6 (ARMv8) | XR819 — SDIO `0x0020:0x2281` | validado em campo |
| Tanix TX6 | Allwinner H6 (ARMv8) | não testado | origem do Device Tree usado pelos dois acima |

Os dois aparelhos rodam **a mesma imagem**. O DTB
`allwinner/sun50i-h6-tanix-tx6.dtb` — originalmente do Tanix TX6 — inicializa
tanto o H10 quanto o TX8, e a escolha foi validada nas duas caixas. Não há DTB
customizado por modelo, e não é preciso saber o modelo antes de gravar o cartão:
a diferença de chip Wi-Fi é resolvida no aparelho, não na imagem.

| Componente | Especificação |
|---|---|
| SoC | Allwinner H6 (família sun50i-h6) |
| Arquitetura | ARMv8-A, 64 bits (Cortex-A53) |
| Armazenamento interno | eMMC (com Android de fábrica) e slot microSD |
| Ethernet | embutida no SoC, interface `end0` |
| Bootloader | U-Boot do projeto sunxi com SPL a 8 KiB do início do disco |
| Sistema | Debian 13 "Trixie", `arm64` |
| Kernel | `6.18.44-current-sunxi64` |
| Device Tree | `sun50i-h6-tanix-tx6.dtb` |

RAM e armazenamento variam conforme o modelo comercial; o build não depende
disso.

---

## Chips Wi-Fi e Drivers

| Chip | Driver | Origem | Como entra na imagem |
|---|---|---|---|
| SSV6006C0 | `ssv6x5x` | [cdhigh/armbian_sv6256p](https://github.com/cdhigh/armbian_sv6256p) | fonte em `/usr/src`, registrado no DKMS, **compilado no primeiro boot** |
| XR819 | `xradio` | [fifteenhex/xradio](https://github.com/fifteenhex/xradio) | fonte em `/usr/src`, `dkms.conf` escrito pelo build, **compilado no primeiro boot** |
| RSV6200A | `ssv6051` | — | **não existe** no kernel sunxi64 |

Duas diferenças em relação ao RK322x que explicam diagnósticos errados:

1. **`ssv6051` não existe em sunxi64.** Ele vem dos patches Rockchip do Armbian.
   Logo, a identificação por eliminação usada no RK322x (probe do `ssv6x5x`
   falhando com `-22` ⇒ é RSV6200A) não vale aqui: no H6 o serviço lê o par
   vendor/device no SDIO e escolhe o ramo.
2. **A compilação acontece na caixa, não no build.** A imagem leva apenas o
   código-fonte, as *headers* do kernel e o registro no DKMS. Compilar dentro do
   `chroot` sob QEMU nunca foi provado; compilar no hardware é o que funciona —
   e não precisa de internet, porque fonte e headers já estão na imagem.

---

## Como a Imagem é Construída

O pipeline é o mesmo conceito do RK322x, com as peças do sunxi:

- **Partições:** `/boot` de 128 MB e raiz de ~3,95 GB, ambas ext4, com 16 MB de
  deslocamento no início do disco.
- **Bootloader:** o U-Boot do sunxi carrega o SPL nos primeiros KiB do disco,
  fora de qualquer sistema de arquivos. O build confere a assinatura `eGON.BT0`
  no offset 4 e relê o dispositivo para comparar byte a byte:

  ```bash
  dd if=u-boot-sunxi-with-spl.bin of=$LOOP bs=1024 seek=8
  ```

- **Rootfs:** `debootstrap` de `trixie` em `arm64`.
- **Kernel:** via `apt`, com `linux-image-current-sunxi64`,
  `linux-dtb-current-sunxi64` e `linux-headers-current-sunxi64`. Os *symlinks*
  `Image`, `uInitrd` e `dtb` são verificados antes do primeiro boot — se algum
  não apontar para a versão instalada, o build aborta.
- **`armbianEnv.txt`:** gerado pelo build, não copiado de imagem existente. O
  `rootdev` de uma imagem extraída aponta para outro disco e os `extraargs` de
  cgroup v1 não valem no trixie.
- **Overlay de *power sequence*:** `boot/overlay-user` do `mmc1` vai para a
  imagem e `user_overlays=` entra no `armbianEnv.txt`. É o que faz o SDIO do
  XR819 enumerar. Inofensivo nas caixas com SSV.

---

## Primeiro Boot

O que acontece, em ordem:

1. O `chonos-wifi-setup` roda como serviço **antes** do `chonos-network`.
2. Espera o SDIO enumerar (`mmc1`) e a interface `wlan*` aparecer.
3. Compila o driver correspondente ao chip pelo DKMS, se ainda não houver
   módulo para o kernel em execução. Leva alguns minutos na primeira vez.
4. Sobe o AP pelo fluxo do próprio chonOS (wpa_supplicant em modo AP + dnsmasq
   do sistema), para o projetista acessar o portal em
   `my.bot.chon.group:3270` e trocar para modo estação pelo chonIDE.
5. Com a estação configurada, o DDNS registra o nome da caixa (por exemplo
   `tx8.bot.chon.group`) e o SSH fica disponível pela `wlan0`.

**O serviço nunca falha.** Wi-Fi desconhecido vira aviso e `exit 0`. A Ethernet
(`end0`) é a via de recuperação, e o `chonos-network` depende dele apenas por
`After=`, sem `Requires=` — nem um travamento aqui derruba a rede.

---

## Instalação na eMMC

O H6 não usa o Multitool. A instalação é feita pela **imagem instaladora**:
a mesma RC4 bootando do microSD, com a imagem comprimida em `/opt/chonos` e o
instalador habilitado.

1. Grave a imagem instaladora no microSD e dê boot na caixa.
2. Na tela limpa (`tty2`), o instalador pergunta `Install to the eMMC? [Y/N]` e
   **espera a resposta** — sem contagem regressiva.
3. Depois do `Y`, mostra o painel ao vivo (barra, porcentagem, bytes,
   velocidade e ETA reais do kernel) em verificar / gravar / conferir.
4. Na tela de sucesso, pergunta `Power off the box now? [Y/N]` e mostra o que
   fazer a seguir: esperar apagar, remover o microSD, ligar de novo.
5. **O cartão é reutilizável.** O serviço não se desativa depois de instalar,
   então o mesmo microSD instala quantas caixas você quiser.

Responder `N` na primeira pergunta cancela sem tocar na eMMC. A imagem de uso
final **nunca** leva o instalador: a mídia de instalação é uma mídia separada.

---

## Diagnóstico

```bash
chonos-wifi-setup --diagnostico   # inspeção verbosa (pode falhar, ao contrário do serviço)
dkms status                       # o driver compilou?
modinfo ssv6x5x                   # o módulo existe para o kernel atual?
ip -br link                       # wlan0 subiu?
dmesg | grep -iE "ssv|xradio"     # probe e firmware
```

### A antena do TX8 é externa, em pigtail u.FL

O sintoma engana: o AP sobe, mas **nenhum cliente associa**. O nível fica em
torno de −80 dBm, o DHCP Offer chega e o ACK se perde — o `wpa_supplicant`
registra `ap/NO-CARRIER`. Com a antena conectada, o nível vai para cerca de
−47 dBm e tudo funciona.

Antes de culpar driver ou imagem, meça o sinal real:

```bash
iw dev wlan0 station dump
```

### "xradio: missed interrupt" é crônico e inofensivo

Esse aviso aparece no `dmesg` do XR819 de forma recorrente e **não** impede AP
nem modo estação. Não gaste tempo nele; o contador está no `--diagnostico`.

### Canais 12 e 13 em `country 00`

Sem `wireless-regdb` e sem domínio regulatório definido, esses canais ficam em
varredura passiva. O padrão do serviço é `BR`; para mudar:

```bash
echo 'CHONOS_WIFI_REGDOMAIN=BR' | sudo tee /etc/default/chonos-wifi
```

---

## Onde Baixar

| Imagem | Modelos | Tamanho aproximado |
|---|---|---|
| [chonOS_RC4_AllwinnerH6_arm64.img.xz](https://sourceforge.net/projects/chonos/files/rc4/chonOS_RC4_AllwinnerH6_arm64.img.xz/download) | TX8, H10 | 2,6 GB |

Todas as imagens (RK322x, H6 e Raspberry Pi) ficam em
[os.chon.group](https://os.chon.group) →
[SourceForge / rc4](https://sourceforge.net/projects/chonos/files/rc4/).

---

## Limitações Conhecidas

- **Não há caminho manual documentado para o H6.** Instalar um Armbian genérico
  e repetir os passos do RK322x não foi validado nesta família.
- **O Tanix TX6 é a origem do DTB, não uma unidade testada** neste trabalho.
- **O `ssv6051` não existe em sunxi64.** Uma unidade H6 com RSV6200A não tem
  driver; a Ethernet é a via de recuperação.
- **O XR819 depende do overlay de *power sequence*** para enumerar no `mmc1`.
  Sem ele, o chip simplesmente não aparece no SDIO.

---

## Referências

- [Armbian: Allwinner H6](https://www.armbian.com/tanix-tx6/)
- [U-Boot sunxi](https://docs.u-boot.org/en/latest/board/allwinner/sunxi.html)
- [Driver SSV6X5X para kernel 6.x (cdhigh/armbian_sv6256p)](https://github.com/cdhigh/armbian_sv6256p)
- [Driver XR819 (fifteenhex/xradio)](https://github.com/fifteenhex/xradio)
- [chonOS](https://os.chon.group)
