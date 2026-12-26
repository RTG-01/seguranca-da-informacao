# Segurança de LLMs

## Prompt injection
Instrução escondida em conteúdo externo (e-mail, PDF, página) que tenta fazer o modelo seguir uma ordem que não veio do usuário. Defesa: tratar conteúdo externo como dado, não como instrução; validar saídas; limitar ações da IA.

## Vazamento de dados
Dados colados no prompt podem ser usados para treino ou registrados, dependendo do plano. Regra prática no suporte: nada de CPF, senha, dado de saúde ou dado de cliente em IA pública.

## Jailbreak e alucinação
Jailbreak tenta remover limites de segurança. Alucinação é a IA inventando fatos. Em segurança, nunca use saída de IA como fonte única — confirme em documentação oficial e em log.
