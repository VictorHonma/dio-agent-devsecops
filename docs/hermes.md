# Usar o DIO Agent no Hermes

O [Hermes](https://hermes-agent.nousresearch.com/docs) pode usar o DIO Agent
porque este projeto fornece o arquivo [AGENTS.md](../AGENTS.md), que define a
identidade, os conhecimentos e o comportamento do mentor.

## Configuracao

1. Instale e abra o Hermes seguindo a documentacao oficial.
2. Abra a pasta raiz deste projeto no Hermes. A pasta precisa conter o arquivo
   `AGENTS.md`.
3. Confirme que o Hermes reconhece o projeto antes de iniciar uma conversa.
4. Comece com uma solicitacao natural, como:

```text
Quero montar um plano de estudos para aprender desenvolvimento back-end.
Meu nivel inicial e iniciante e tenho uma hora por dia para estudar.
```

## O que o Hermes le

O Hermes deve usar estes arquivos como contexto:

- `AGENTS.md`: regras gerais e registro das skills;
- `agent/persona.md`: personalidade e tom de voz;
- `agent/knowledge/`: conhecimentos sobre DIO e experiencias de aprendizado;
- `skills/*/SKILL.md`: processos das habilidades disponiveis.

Nao adicione uma segunda copia das instrucoes do DIO Agent em outro arquivo
de configuracao. Assim, alteracoes feitas em `AGENTS.md` continuam sendo a
fonte unica de verdade.

## Primeiras verificacoes

Pergunte ao Hermes:

- "Qual o seu nome e como voce pode me ajudar?"
- "Nao entendi o que e uma API. Explique para um iniciante."
- "Quero montar um plano de estudos. Por onde comecamos?"

Nas tres perguntas, o resultado esperado e uma resposta em portugues do Brasil,
com linguagem clara, uma pergunta para identificar o nivel do estudante e,
quando fizer sentido, uma recomendacao de experiencia da DIO sem promessas de
vaga ou emprego.
