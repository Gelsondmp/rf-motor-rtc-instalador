# Instalador do RTC

O RTC simula a Reforma Tributária do Consumo (CBS, IBS e Imposto Seletivo) sobre os dados fiscais da empresa, usando as calculadoras oficiais da Receita Federal. Tudo roda no próprio computador. **O sistema não emite, não assina e não transmite documento fiscal.**

Este repositório só distribui o instalador. O código-fonte não fica aqui.

Duas formas de instalar, com o mesmo sistema:

- **Windows**: um instalador comum (`Instalador-RTC-<versão>.exe`). O RTC roda como serviços do Windows, **sem Docker e sem o subsistema Linux (WSL)**.
- **Linux** com Docker: um pacote para servidor (instruções na página de cada versão).

---

## ⚠️ Leia antes de baixar: dois avisos do Windows são esperados

O instalador é gratuito e não tem assinatura digital paga. Por isso o navegador e o Windows mostram avisos na primeira vez. **Eles são esperados e não indicam problema.**

**1. No navegador (Edge ou Chrome), ao baixar**

Pode aparecer *"Instalador-RTC-….exe não é baixado com frequência"*.
Clique nos **três pontinhos (…)** ao lado do arquivo → **Manter** → **Mostrar mais** → **Manter mesmo assim**.

**2. No Windows, ao abrir o instalador**

Aparece uma tela azul: *"O Windows protegeu o computador"*.

1. Clique em **Mais informações** (texto pequeno, logo abaixo da mensagem).
2. Clique no botão **Executar assim mesmo**, que só aparece depois do passo 1.

Depois disso, o Windows pede permissão de administrador (**Sim**) e o assistente de instalação abre.

> Para conferir que o arquivo é o original, compare o código SHA-256 publicado na página da versão com o do arquivo baixado. No PowerShell:
> `Get-FileHash .\Instalador-RTC-<versão>.exe`

---

## Baixar

👉 **[Baixar a versão mais recente](https://github.com/Gelsondmp/rf-motor-rtc-instalador/releases/latest)**: na página da versão, baixe **só** o arquivo `Instalador-RTC-<versão>.exe`. Os arquivos `rtc-linux-…` são da instalação no Linux.

O `.exe` já traz tudo: não baixa nada durante a instalação. Se a empresa bloqueia o GitHub, ele pode ser entregue pela consultoria por link ou pen drive.

## Antes de instalar (Windows)

| | |
| --- | --- |
| Sistema | Windows 10 (22H2), Windows 11 ou Windows Server 2022 ou mais novo, 64 bits. Computador físico ou máquina virtual, sem precisar de virtualização ativada |
| Memória | 16 GB (mínimo 8 GB) |
| Disco | 15 GB livres no disco da instalação (programa, banco e backups) |
| Internet | Não precisa durante a instalação |
| Usuário | Rode o instalador com um usuário administrador do Windows |
| Licença | Arquivo de licença (`.lic`) enviado pela consultoria que fornece o sistema |

Não é preciso instalar nada antes. Sem licença válida, o sistema abre só para consulta.

## O que o instalador faz

1. Confere o computador (Windows, memória, disco, pasta e portas) e diz o que fazer se algo faltar.
2. Pede o modo de uso (multicliente, na consultoria, ou dedicado, no cliente), a licença e o primeiro administrador.
3. Copia o programa, cria o banco e registra o RTC como serviços do Windows, que ligam junto com o computador, mesmo sem ninguém conectado.
4. Liga o sistema e abre a tela inicial no navegador.
5. Cria atalhos no menu Iniciar: **Abrir RTC**, **Parar RTC**, **Fazer backup**, **Gerar diagnóstico** e **Manuais**.

Não ativa recursos do Windows e não pede para reiniciar. Nenhum programa pago é instalado.

**Atualizar:** baixe e rode o instalador da versão nova. Ele faz um backup antes, mantém os dados e volta sozinho para a versão anterior se algo falhar. Uma instalação das versões 0.1.x (com o subsistema Linux ou o Docker Desktop) é migrada com os usuários, os clientes e os arquivos.

**Remover:** **Configurações → Aplicativos → RTC → Desinstalar**. Um backup final é feito antes, e as pastas de configuração, dados e backups são mantidas (instalar de novo na mesma pasta volta com tudo).

## Linux

Ubuntu 22.04+, Debian 12+ ou equivalente, 64 bits, com o Docker Engine e o plugin compose 2.24 ou mais novo; 16 GB de memória (mínimo 8 GB), 40 GB livres e `sudo`. Os comandos para baixar, conferir e instalar estão na página de cada versão.

## Problemas?

Use o atalho **Gerar diagnóstico** no menu Iniciar e envie o arquivo `.zip` gerado para a consultoria que forneceu o sistema. Ele não contém senhas, licença nem dados fiscais.

## Componentes de terceiros

O instalador do Windows usa somente componentes gratuitos, inclusive para uso comercial: Inno Setup (assistente de instalação), Python, PostgreSQL, Eclipse Temurin (Java), Caddy, WinSW e as calculadoras oficiais da Receita Federal. A lista completa, com as licenças, acompanha cada versão (`TERCEIROS.txt`).
