# DIO Agent: mentor de AppSec e DevSecOps

Especialização do [DIO Agent](https://github.com/digitalinnovationone/dio-agent) em análise de vulnerabilidades, feita como Desafio de Projeto da DIO. Nenhum modelo foi treinado: o agente aprende pelo que está escrito nos arquivos.

## A especialização e por quê

O foco é analisar vulnerabilidades e conscientizar sobre boas práticas de segurança. Em vez de responder direto, o agente deve entender o contexto, avaliar o risco e orientar a correção.

## O que foi criado ou alterado

| Arquivo | O que faz |
|---|---|
| `skills/vulnerability-analysis/SKILL.md` | Roteiro que o agente segue na análise |
| `skills/vulnerability-analysis/README.md` | Explica a skill para pessoas |
| `agent/knowledge/security-basics.md` | Conceitos, tríade CIA e boas práticas |
| `agent/persona.md` | Comportamento do agente em segurança |
| `AGENTS.md` | Registra a skill e o conhecimento |
| `lab/app.py` | Login de laboratório, já corrigido |

A primeira versão da skill foi escrita por mim e revisada com ajuda de IA.

## Melhoria escolhida: DevSecOps

A skill orienta revisar cada alteração antes da produção, classificar o risco em um formato fixo e dar um veredito: bloqueada, aprovada com ressalvas ou aprovada.

## Como rodar

As aulas usam o Hermes, mas não consegui utilizá-lo. Executei o projeto com o **GitHub Copilot no VS Code** (Copilot Fusion).

1. Baixe este repositório.
2. Abra no VS Code a pasta que contém o `AGENTS.md`.
3. Abra um chat novo do Copilot.
4. Pergunte: `Quem é você e quais skills existem neste projeto?`
5. Peça: `Revise a segurança de lab/app.py antes de ir para produção.`
6. Dar o veredito: bloqueada, aprovada com ressalvas ou aprovada

## Testes

### 1. SQL Injection no login

A versão inicial montava a consulta juntando o que a pessoa digitava:

```python
query = f"SELECT * FROM usuarios WHERE usuario = '{usuario}' AND senha = '{senha}'"
cursor.execute(query)
```

O agente apontou SQL Injection de severidade alta, citou a técnica MITRE ATT&CK T1190 (para o caso de o login estar exposto publicamente) e aplicou a consulta parametrizada.

![Análise do app.py](evidencias/01-analise-app.png)

### 2. Identidade e skills

![DIO Agent listando as skills](evidencias/02-skills.png)

### 3. Nova revisão após a correção

O agente não identificou SQL Injection no arquivo revisado e não o alterou.

![Revisão do código corrigido](evidencias/03-revisao.png)

### 4. Servidor Ubuntu exposto

Antes de sugerir comandos, o agente perguntou quais serviços estavam acessíveis pela internet.

![Pergunta de contexto](evidencias/04-ubuntu.png)

## Limitações e próximos passos

- A revisão do código corrigido não mostrou probabilidade nem veredito, apesar de a skill pedir.
- A correção foi avaliada pela leitura do código, sem teste de execução.
- O login compara a senha diretamente. O próximo passo é verificar o armazenamento e usar hash.

## Aviso

Os testes devem ser feitos somente em códigos e servidores próprios ou com autorização.
