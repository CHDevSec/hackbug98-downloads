# HACKBUG 98: downloads

Instaladores do **HACKBUG 98**, o jogo de PC com cara de 1999 que ensina cibersegurança na prática.

Site do jogo: [hackbug98.com.br](https://hackbug98.com.br)

## Antes de baixar

- **Baixar é de graça, mas o jogo só abre com uma chave de licença.** A chave é paga, pessoal e vai no teu nome. O jogo está em beta fechado: por enquanto as chaves saem por convite, pelo direct do [@hackbug98](https://www.instagram.com/hackbug98) no Instagram.
- É um programa de computador. Não roda no celular.
- Precisa de internet só uma vez, pra ativar a chave. Depois roda sem.

## Qual arquivo baixar

Os arquivos ficam em [Releases](../../releases/latest).

| Teu computador | Arquivo |
|---|---|
| Windows 10 ou 11 | `HACKBUG.98_<versão>_x64-setup.exe` |
| Mac com chip Apple (M1 em diante) | `HACKBUG.98_<versão>_aarch64.dmg` |
| Mac com Intel | `HACKBUG.98_<versão>_x64.dmg` |
| Ubuntu, Mint, Debian | `HACKBUG.98_<versão>_amd64.deb` |
| Fedora, openSUSE | `HACKBUG.98-<versão>-1.x86_64.rpm` |
| Arch e outros Linux | `HACKBUG.98_<versão>_amd64.AppImage` |

## Instalar

**Windows:** abre o `.exe`. Na tela azul "O Windows protegeu o computador", clica em **Mais informações** e depois em **Executar assim mesmo**. O instalador ainda não tem assinatura paga, por isso o aviso.

**Mac:** abre o `.dmg` e arrasta o jogo pra Aplicativos. Na primeira abertura o Mac bloqueia: vai em **Ajustes do Sistema, Privacidade e Segurança** e clica em **Abrir Mesmo Assim**.

**Linux:**

```
sudo apt install ./HACKBUG.98_<versão>_amd64.deb        # Ubuntu, Mint, Debian
sudo dnf install ./HACKBUG.98-<versão>-1.x86_64.rpm     # Fedora
chmod +x HACKBUG.98_<versão>_amd64.AppImage && ./HACKBUG.98_<versão>_amd64.AppImage
```

## Ativar

1. Abre o jogo e aperta INICIAR.
2. Vai na aba CHAVE, cola a chave que tu recebeu (começa com `HB98-`) e aperta Enter.
3. O jogo confirma pela internet e entra. Cada chave vale em até 3 computadores teus.

## Atualizar

Baixa o instalador novo e instala por cima. Teu progresso e tua chave continuam.

## Conferir o arquivo

Cada versão traz um `SHA256SUMS.txt` com a soma de verificação de cada instalador.

---

HACKBUG 98 é um produto educacional da [CHDevSec](https://chdevsec.com.br). Este repositório guarda só os instaladores; o código do jogo não é público.
