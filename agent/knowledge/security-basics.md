# Fundamentos de segurança

## Conceitos

- **Vulnerabilidade:** uma fraqueza em um sistema, código ou configuração. Exemplo: um login que monta o SQL juntando o que a pessoa digitou.
- **Ameaça:** algo ou alguém que pode aproveitar essa fraqueza. Exemplo: um atacante tentando entrar sem senha.
- **Risco:** a chance de a ameaça explorar a vulnerabilidade, considerada junto com o impacto que isso causaria.

Em uma comparação: a porta destrancada é a vulnerabilidade, o ladrão é a ameaça e a possibilidade de a casa ser roubada, com o prejuízo que isso traz, é o risco.

## Tríade CIA

- **Confidencialidade:** só quem tem permissão acessa a informação.
- **Integridade:** a informação não é alterada indevidamente.
- **Disponibilidade:** o sistema e os dados estão acessíveis quando necessário.

## Boas práticas

- Usar consultas parametrizadas e validar as entradas.
- Nunca deixar senhas, tokens ou chaves escritos no código.
- Guardar senhas com algoritmos de hash próprios para isso, como Argon2 ou bcrypt.
- Dar a cada usuário e serviço apenas o acesso necessário (menor privilégio).
- Manter sistemas e dependências atualizados.
- Expor na internet somente o que for preciso.
- Ativar autenticação em dois fatores quando possível.
- Registrar e monitorar atividades, e manter backups testados.

## DevSecOps

É incluir segurança em todas as etapas do desenvolvimento. Cada alteração é revisada antes de ir para produção, e o que for corrigido é analisado novamente.