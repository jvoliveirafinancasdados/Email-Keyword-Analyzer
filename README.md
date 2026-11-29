# Palavras-chave em e-mails

**Automação de dados · Python · IMAP · Excel**

Quais mensagens contêm os termos pesquisados e quantas vezes cada termo aparece? O aplicativo coleta dados da caixa de entrada, normaliza o texto e organiza a contagem em uma linha por mensagem.

## Fluxo e métricas

| Etapa | Comportamento verificável |
| --- | --- |
| Extração | IMAP sobre SSL para Outlook/Office 365, com até 20 IDs de mensagem por execução |
| Transformação | Usa a parte `text/plain` em mensagens multipartes, converte o texto para minúsculas e normaliza espaços |
| Contagem | Conta substrings não sobrepostas, com uma coluna por termo |
| Exportação | Gera `emails_processados.xlsx` com assunto, remetente, data e contagens |

Confira a implementação em [main.py](./main.py). O limite e o nome do arquivo acima refletem o código.

## Rodar localmente

```bash
python -m pip install flet pandas openpyxl
python main.py
```

A autenticação depende da configuração da conta e do servidor IMAP. Para validar a exportação, use uma caixa de teste com mensagens de exemplo. Consulte a [licença](./LICENSE) antes de redistribuir o código.

[Portfólio de João Victor Oliveira](https://github.com/jvoliveirafinancasdados)
