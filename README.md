# RPA Procont — Automação Fiscal

> Robôs em Python que automatizam rotinas do setor fiscal de um escritório de contabilidade: consultas no e-CAC e na PGFN, emissão de guias, download de documentos e envio de relatórios por e-mail.
>
> Desenvolvido durante meu estágio na **Procont Assessoria Contábil**, para a rotina real da equipe fiscal.

![Python](https://img.shields.io/badge/Python_3.11-3776AB?style=flat&logo=python&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)

## O problema

A equipe fiscal fazia à mão, empresa por empresa, consultas repetitivas em portais do governo: entrar no e-CAC, verificar pendências, emitir DARFs de parcelamento na PGFN, baixar notas nos portais das prefeituras e mandar tudo por e-mail. Com dezenas de CPFs e CNPJs por mês, isso consumia horas de trabalho.

## A solução

Um pipeline de robôs que lê a lista de clientes de uma planilha Excel, navega nos portais sozinho, baixa os documentos e envia o resultado. Cada execução gera um relatório e um log.

| Script | O que faz |
|---|---|
| `rpap2.py` | Fluxo 1: consulta de pendências e parcelamentos no **e-CAC** para cada CPF/CNPJ da planilha |
| `rpa2dif.py` | Fluxo 4: **PGFN / Regularize**, com emissão de DARFs e documentos de parcelamento |
| `consultaNotas.py` | Consulta e download de notas e guias nos portais de **Salvador, Camaçari e Simões Filho** |
| `consultaRelPend.py` | Consulta de relatórios de pendências |
| `rpa2taskdo.py` | Integração com o sistema de tarefas **Task.do** |
| `rpa2envioemail.py` | Envio automático dos documentos por e-mail |
| `rpa_config.py` | Configuração compartilhada, logs e relatório de execução |

### Destaques técnicos

- **Automação de navegador com Playwright** (assíncrono), conectando a um Chrome já aberto via CDP para reaproveitar a sessão em que o usuário já fez login.
- **Resolução de CAPTCHA:** OCR com `ddddocr` e pré-processamento de imagem com OpenCV (binarização e morfologia) nos portais municipais, e a API do 2Captcha para o hCaptcha da PGFN.
- **Tolerância a falhas:** novas tentativas configuráveis, e cada CPF/CNPJ é processado de forma independente, então um erro não derruba o lote inteiro.
- **Credenciais fora do código:** tudo fica em um `config.json` local, ignorado pelo Git e criado em branco na primeira execução.
- **Rastreabilidade:** os quatro robôs compartilham um *run id*, o que permite agrupar os relatórios de uma mesma execução.
- **CI/CD:** workflows do GitHub Actions compilam os scripts em `.exe` com PyInstaller em um runner Windows, prontos para a equipe usar sem instalar Python.

## Como executar

```bash
pip install pandas openpyxl playwright opencv-python ddddocr numpy pillow requests
playwright install chromium

python rpap2.py   # na primeira execução, cria o config.json e pede para preenchê-lo
```

Exemplo de `config.json`:

```json
{
  "planilha_fluxo1": "empresas.xlsx",
  "planilha_fluxo4": "parcelamentos.xlsx",
  "chrome_cdp": "http://127.0.0.1:9222",
  "senhas_pgfn": [],
  "email_remetente": "",
  "email_senha": "",
  "email_destinatario": "",
  "api_key_2captcha": "",
  "max_tentativas": 2
}
```

Para gerar os executáveis, basta um push na `main` ou rodar o workflow manualmente em **Actions**. Os `.exe` ficam disponíveis como artefatos.

## Estrutura

```
.github/workflows/   # build dos .exe (Windows + PyInstaller)
rpap2.py             # e-CAC
rpa2dif.py           # PGFN Regularize
consultaNotas.py     # portais municipais
consultaRelPend.py   # relatórios de pendências
rpa2taskdo.py        # Task.do
rpa2envioemail.py    # envio de e-mails
rpa_config.py        # configuração, log e relatórios
```

---

## 🇺🇸 English

**Python RPA bots for an accounting firm's tax department.** I built them during my internship at Procont Assessoria Contábil for the team's real day-to-day routine.

The bots read a list of clients (CPF/CNPJ) from an Excel sheet and take care of the repetitive work: checking pending tax issues on Brazil's federal tax portal (e-CAC), issuing installment payment slips on PGFN, downloading invoices from city portals, syncing with a task manager, and emailing the results. Highlights include async browser automation with Playwright over CDP, CAPTCHA solving (OCR with ddddocr + OpenCV preprocessing for image CAPTCHAs, 2Captcha for hCaptcha), per-record retries, credentials kept out of the code, and GitHub Actions workflows that build Windows executables with PyInstaller.

---

Desenvolvido por **[Amanda Bonfim](https://github.com/amandabonfim05)**
