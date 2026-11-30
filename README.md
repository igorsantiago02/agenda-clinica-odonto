# Agenda Clínica

Agenda de consultas para clínica-escola de Odontologia (Natal/RN). É um app que se instala no celular (PWA), funciona sem internet e guarda tudo só no aparelho de quem usa.

**Acesse:** [agendaclinicodonto.netlify.app](https://agendaclinicodonto.netlify.app)

<img src="docs/tela-celular.png" alt="Tela da agenda no celular" width="300">

## O que faz

- Calendário mensal com os horários da tarde e da noite de cada dia
- Agendamento com paciente, telefone, procedimento e observação
- Status de cada consulta (confirmada, falta etc.) e resumo do mês
- Botão para confirmar a consulta pelo WhatsApp com mensagem pronta
- Clínicas em destaque por dia da semana e período (ex.: "Clínica do Idoso", às terças), com cor própria
- Feriados de Natal/RN marcados no calendário
- Busca de pacientes
- Exportar e importar os dados em `.json` (backup)

## Privacidade

Não há servidor nem banco de dados: as consultas ficam salvas apenas no navegador do aparelho (armazenamento local). Ninguém mais vê os dados dos pacientes. Por isso o backup pelo menu (engrenagem > Exportar dados) é importante antes de trocar ou formatar o celular.

## Como funciona

| Arquivo | Para que serve |
|---|---|
| `index.html` | O app inteiro: interface, calendário, feriados e regras |
| `manifest.webmanifest` | Faz o Android e o iPhone tratarem o site como aplicativo |
| `sw.js` | Service worker: guarda os arquivos para usar offline |
| `icone-*.png` | Ícones da tela inicial |
| `LEIA-ME.txt` | Passo a passo de publicação, instalação e backup |

Sem dependências e sem etapa de build: HTML, CSS e JavaScript puros.

## Rodar localmente

```bash
npx serve .
```

Abra o endereço indicado no navegador. O service worker só funciona em `localhost` ou em HTTPS.

## Publicação

O site está no Netlify (publicação por arrastar a pasta em app.netlify.com/drop). Instruções completas em [LEIA-ME.txt](LEIA-ME.txt).

## Autor

Desenvolvido por **Igor Santiago**. [LinkedIn](https://www.linkedin.com/in/igor-santiago-68a74a343/) · [GitHub](https://github.com/igorsantiago02)
