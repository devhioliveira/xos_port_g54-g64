<!-- Before publishing: validate the Windows installer, confirm ROM/module links, firmware and checksum. -->

<p align="center">
  <img src="screenshots/banner.jpg" alt="XOS — Made by DevHiOliveira" width="100%" />
</p>

<h1 align="center">XOS 15</h1>
<h3 align="center">Rebuilt from the ground up.<br>Reconstruída do zero.</h3>

<p align="center">Moto G54 5G · Moto G64 5G</p>

<p align="center">
  <a href="https://drive.google.com/file/d/1wR501wzH3F05_HFIYOVw0Ua9hGshOV8C/view?usp=sharing"><b>Download XOS</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/devhioliveira/xos_port_g54-g64/releases">Releases</a> &nbsp;·&nbsp;
  <a href="https://t.me/devhisupport">Support</a>
</p>

<p align="center">
  <a href="#english"><b>English</b></a> &nbsp;|&nbsp;
  <a href="#português-brasil"><b>Português (Brasil)</b></a> &nbsp;|&nbsp;
  <a href="#gallery--galeria">Gallery / Galeria</a>
</p>

---

## English

### Familiar in every way. New from the ground up.

XOS is back. Completely rebuilt from scratch by DevHiOliveira, with the original XOS experience, refined performance and thoughtful improvements for your Moto.

<table>
  <tr>
    <td width="50%" align="center"><h2>60 FPS</h2><b>Native Infinix camera</b><br>Maximum image quality. Fluid video.</td>
    <td width="50%" align="center"><h2>DT2W</h2><b>Exclusive to this port</b><br>Two taps. Display on.</td>
  </tr>
  <tr>
    <td align="center"><h2>Rebuilt</h2><b>A whole new port</b><br>Developed entirely from scratch.</td>
    <td align="center"><h2>Completer</h2><b>More XOS. Your choice.</b><br>An optional companion module.</td>
  </tr>
</table>

### Designed to feel like XOS.

<p align="center">
  <img src="screenshots/home.jpg" alt="Home screen" width="30%" />
  <img src="screenshots/qs.jpg" alt="Quick Settings" width="30%" />
  <img src="screenshots/dynamicbar.jpg" alt="Dynamic Bar" width="30%" />
</p>

Flagship animations, Dynamic Bar, Game Mode with Turbo Mode, native Infinix camera with 2K and 60 FPS recording support, and a responsive interface with system and Wi-Fi optimizations. Google Play Store is preinstalled.

<details>
<summary><b>What works</b></summary>

- Fingerprint sensor, Wi-Fi and Bluetooth
- SIM calls, mobile data and hotspot
- Display brightness, speakers and microphone
- Double Tap to Wake (DT2W)

</details>

<details>
<summary><b>Discover Infinix AI</b></summary>

- **Folax Smart Touch** — smart touch features.
- **Call Assistant** — real-time translation, summaries and AI call answering.
- **Social Assistant** — two-way translation and call summaries.
- **Writing Assistant** — rewriting, proofreading, summaries and research.
- **Recording Summary** — transcription and summaries.
- **AI Visual Enhancer** — improved clarity for low-resolution videos.

Availability may vary with installed components, region, language and connectivity.

</details>

### Download

| | Details |
| :--- | :--- |
| Version | XOS 15.0.3.127 EU Stable |
| Devices | Moto G54 5G / Moto G64 5G |
| Required firmware | `V1TDS35H.83-20-5-6` |
| Base device | Infinix Note 40 5G |

<p align="center">
  <a href="https://drive.google.com/file/d/1wR501wzH3F05_HFIYOVw0Ua9hGshOV8C/view?usp=sharing"><b>Download ROM · Google Drive</b></a><br>
  <a href="https://github.com/devhioliveira/xos_port_g54-g64/releases">GitHub Releases</a>
</p>

**MD5:** `a2a75703ffcaac7765e15fcaa69f6098`

Verify the archive checksum before installing.

### Installation

> [!WARNING]
> A clean installation erases your personal data and changes system security protections. Back up everything first. An unlocked bootloader and the required firmware are mandatory. Use only a validated installer for your device.

<details>
<summary><b>Windows</b> — Platform-Tools included</summary>

1. Extract the complete ROM ZIP. Fastboot is already included for Windows; no separate Platform-Tools download is required.
2. Boot your phone into fastboot mode and connect it to your PC. Disconnect any other Android devices.
3. Open `install-windows.bat` and follow the on-screen instructions.

If the phone is not detected, check your Motorola USB drivers.

</details>

<details>
<summary><b>Linux</b> — Install fastboot first</summary>

Install the required tools for your distribution:

**Debian / Ubuntu**

```bash
sudo apt update
sudo apt install fastboot
```

**Arch Linux**

```bash
sudo pacman -S android-tools
```

Extract the ROM ZIP, boot your phone into fastboot mode and connect it to your PC. Disconnect any other Android devices. Open a terminal in the extracted folder and run:

```bash
bash install-linux.sh
```

Follow the on-screen instructions.

</details>

Once installation completes without errors, confirm the data wipe with `Y` when switching ROMs, then confirm the reboot with `Y`. Never disconnect the phone during installation. If flashing fails or an unexpected warning appears, do not reboot into Android; contact support.

### XOS Completer. More, when you want it.

Enjoy XOS as it is, or install the optional XOS Completer module to bring back additional original XOS components. No Extras folder is needed.

1. Install [KernelSU Manager v3.3.1](https://github.com/tiann/KernelSU/releases/tag/v3.3.1) and verify that KernelSU is active.
2. Install [Meta Magic Mount RS v4.2.0](https://github.com/Tools-cx-app/meta-magic_mount-rs/releases/tag/v4.2.0) through KernelSU.
3. Install [XOS Completer](https://drive.google.com/file/d/10hdUdDCIqgSHlohwasqLBWzfC1ji5AlE/view?usp=sharing) through KernelSU. Reboot as requested by each module.

XOS Completer is also available through [Releases](https://github.com/devhioliveira/xos_port_g54-g64/releases) when published. Root and modules may affect app compatibility and security.

### The people behind XOS.

**EzerMod (@G54USERY)** — For starting the original XOS port.

**DevHiOliveira (@devhioliveira10)** — Sole developer of this entirely rebuilt port.

**To the community. Thank you.**

After I discontinued the original port, you kept asking for XOS to return. Your support inspired me to buy another Moto G54 and rebuild it from scratch. This release is for everyone who kept XOS alive. Thank you for believing in the project.

— DevHiOliveira

[Telegram Support](https://t.me/devhisupport) · [DevHi Channel](https://t.me/devhi00) · [Gallery](#gallery--galeria)

---

## Português (Brasil)

### A XOS que você conhece. Inteiramente nova.

A XOS está de volta. Reconstruída do zero por DevHiOliveira, com a experiência original da XOS, desempenho refinado e melhorias pensadas para o seu Moto.

<table>
  <tr>
    <td width="50%" align="center"><h2>60 FPS</h2><b>Câmera nativa da Infinix</b><br>Máxima qualidade. Vídeos fluidos.</td>
    <td width="50%" align="center"><h2>DT2W</h2><b>Exclusividade deste port</b><br>Dois toques. Tela acesa.</td>
  </tr>
  <tr>
    <td align="center"><h2>Do zero</h2><b>Um port completamente novo</b><br>Reconstruído em sua totalidade.</td>
    <td align="center"><h2>Completer</h2><b>Mais XOS. Sua escolha.</b><br>Um módulo complementar opcional.</td>
  </tr>
</table>

### A essência da XOS, em cada detalhe.

<p align="center">
  <img src="screenshots/home.jpg" alt="Tela inicial" width="30%" />
  <img src="screenshots/qs.jpg" alt="Configurações rápidas" width="30%" />
  <img src="screenshots/dynamicbar.jpg" alt="Dynamic Bar" width="30%" />
</p>

Animações flagship, Dynamic Bar, Game Mode com Turbo Mode, câmera nativa da Infinix com suporte à gravação em 2K e 60 FPS, além de uma interface responsiva com otimizações de sistema e Wi-Fi. A Google Play Store já vem instalada.

<details>
<summary><b>O que funciona</b></summary>

- Sensor de impressão digital, Wi-Fi e Bluetooth
- Chamadas, dados móveis e roteador Wi-Fi
- Controle de brilho, alto-falantes e microfone
- Double Tap to Wake (DT2W)

</details>

<details>
<summary><b>Conheça a IA da Infinix</b></summary>

- **Folax Smart Touch** — recursos inteligentes por toque.
- **Call Assistant** — tradução em tempo real, resumos e atendimento por IA.
- **Social Assistant** — tradução bidirecional e resumos de chamadas.
- **Writing Assistant** — reescrita, correção, resumos e pesquisas.
- **Recording Summary** — transcrição e resumos de gravações.
- **AI Visual Enhancer** — aprimoramento de vídeos em baixa resolução.

A disponibilidade pode variar conforme os componentes instalados, região, idioma e conexão.

</details>

### Download

| | Detalhes |
| :--- | :--- |
| Versão | XOS 15.0.3.127 EU Stable |
| Dispositivos | Moto G54 5G / Moto G64 5G |
| Firmware necessário | `V1TDS35H.83-20-5-6` |
| Dispositivo base | Infinix Note 40 5G |

<p align="center">
  <a href="https://drive.google.com/file/d/1wR501wzH3F05_HFIYOVw0Ua9hGshOV8C/view?usp=sharing"><b>Baixar ROM · Google Drive</b></a><br>
  <a href="https://github.com/devhioliveira/xos_port_g54-g64/releases">GitHub Releases</a>
</p>

**MD5:** `a2a75703ffcaac7765e15fcaa69f6098`

Verifique o checksum do arquivo antes da instalação.

### Instalação

> [!WARNING]
> Uma instalação limpa apaga seus dados pessoais e altera proteções de segurança do sistema. Faça backup antes de começar. É obrigatório ter o bootloader desbloqueado e o firmware necessário. Utilize apenas um instalador validado para seu aparelho.

<details>
<summary><b>Windows</b> — Platform-Tools incluído</summary>

1. Extraia todo o ZIP da ROM. O fastboot já vem incluído para Windows; não é necessário baixar o Platform-Tools separadamente.
2. Inicie o celular no modo fastboot e conecte-o ao PC. Desconecte outros dispositivos Android.
3. Abra `install-windows.bat` e siga as instruções na tela.

Se o celular não for reconhecido, verifique os drivers USB da Motorola.

</details>

<details>
<summary><b>Linux</b> — Instale o fastboot primeiro</summary>

Instale as ferramentas necessárias para sua distribuição:

**Debian / Ubuntu**

```bash
sudo apt update
sudo apt install fastboot
```

**Arch Linux**

```bash
sudo pacman -S android-tools
```

Extraia o ZIP da ROM, inicie o celular no modo fastboot e conecte-o ao PC. Desconecte outros dispositivos Android. Abra o terminal na pasta extraída e execute:

```bash
bash install-linux.sh
```

Siga as instruções na tela.

</details>

Após a conclusão sem erros, confirme a limpeza de dados com `Y` ao trocar de ROM e, em seguida, confirme a reinicialização com `Y`. Nunca desconecte o celular durante a instalação. Se o flash falhar ou aparecer um aviso inesperado, não reinicie no Android; procure o suporte.

### XOS Completer. Mais, quando você quiser.

Aproveite a XOS como ela é ou instale o módulo opcional XOS Completer para recuperar componentes adicionais da XOS original. Não é mais necessária uma pasta Extras.

1. Instale o [KernelSU Manager v3.3.1](https://github.com/tiann/KernelSU/releases/tag/v3.3.1) e verifique se o KernelSU está ativo.
2. Instale o [Meta Magic Mount RS v4.2.0](https://github.com/Tools-cx-app/meta-magic_mount-rs/releases/tag/v4.2.0) pelo KernelSU.
3. Instale o [XOS Completer](https://drive.google.com/file/d/10hdUdDCIqgSHlohwasqLBWzfC1ji5AlE/view?usp=sharing) pelo KernelSU. Reinicie conforme solicitado por cada módulo.

O XOS Completer também estará disponível em [Releases](https://github.com/devhioliveira/xos_port_g54-g64/releases) quando publicado. Root e módulos podem afetar a compatibilidade de aplicativos e a segurança.

### Quem está por trás da XOS.

**EzerMod (@G54USERY)** — Por iniciar o port original da XOS.

**DevHiOliveira (@devhioliveira10)** — Único desenvolvedor deste port inteiramente reconstruído.

**À comunidade. Muito obrigado.**

Depois que descontinuei o port original, vocês continuaram pedindo a volta da XOS. O apoio de vocês me motivou a comprar outro Moto G54 e reconstruir tudo do zero. Este lançamento é para todos que mantiveram a XOS viva. Obrigado por acreditarem no projeto.

— DevHiOliveira

[Suporte no Telegram](https://t.me/devhisupport) · [Canal DevHi](https://t.me/devhi00) · [Galeria](#gallery--galeria)

---

## Gallery / Galeria

<p align="center"><b>Get to know XOS. Conheça a XOS.</b></p>

### Quick Settings & Notifications / Configurações rápidas e notificações

<p align="center">
  <img src="screenshots/qs.jpg" alt="Quick Settings" width="45%" />
  <img src="screenshots/notifications.jpg" alt="Notifications" width="45%" />
</p>

### Home & Lock Screen / Tela inicial e de bloqueio

<p align="center">
  <img src="screenshots/home.jpg" alt="Home screen" width="45%" />
  <img src="screenshots/lockscreen.jpg" alt="Lock screen" width="45%" />
</p>

### Security & Network / Segurança e rede

<p align="center">
  <img src="screenshots/security.jpg" alt="Security" width="45%" />
  <img src="screenshots/network.jpg" alt="Network" width="45%" />
</p>

### Dynamic Bar & Apps / Dynamic Bar e aplicativos

<p align="center">
  <img src="screenshots/dynamicbar.jpg" alt="Dynamic Bar" width="45%" />
  <img src="screenshots/apps.jpg" alt="Apps" width="45%" />
</p>

---

<p align="center">
  <b>Made by DevHiOliveira</b><br>
  <sub>Built for the community. Rebuilt because of the community.<br>Criada para a comunidade. Reconstruída graças à comunidade.</sub><br><br>
  <sub>Unofficial port. Not affiliated with Motorola, Infinix or Transsion.<br>Port não oficial. Sem vínculo com Motorola, Infinix ou Transsion.</sub>
</p>

<p align="center"><a href="#english">English</a> · <a href="#português-brasil">Português</a> · <a href="https://t.me/devhi00">DevHi</a></p>
