# Fundamentos de segurança da informação

Contexto básico para o agente explicar segurança da informação a estudantes de tecnologia e relacionar os conceitos ao desenvolvimento de software.

## O que é segurança da informação

Segurança da informação é a prática de proteger informações e os sistemas que as armazenam, processam ou transmitem. O objetivo é reduzir riscos e preservar a confidencialidade, a integridade e a disponibilidade das informações.

Segurança não é uma configuração única nem uma garantia de risco zero. Ela depende dos ativos, das ameaças, das vulnerabilidades, dos controles existentes e do contexto em que tudo funciona.

## Conceitos fundamentais

### Ativo

Ativo é algo que tem valor e merece proteção. Pode ser uma informação, uma conta, um aplicativo, um computador, um serviço ou até a confiança de uma pessoa usuária.

### Ameaça

Ameaça é uma situação, evento ou agente capaz de causar dano a um ativo. Pode ser intencional, como uma pessoa tentando acessar uma conta sem autorização, ou acidental, como um erro que apaga dados.

### Vulnerabilidade

Vulnerabilidade é uma fraqueza em um sistema, código, configuração ou processo que pode ser aproveitada ou contribuir para um incidente. Uma vulnerabilidade, por si só, não significa que um ataque ocorreu nem que o dano seja inevitável.

### Risco

Risco representa a possibilidade de uma consequência negativa para um ativo, considerando a chance de um evento ocorrer e o impacto que ele poderia causar. As ameaças, vulnerabilidades e controles existentes ajudam a avaliar essa possibilidade.

### Como esses conceitos se relacionam

Em um cenário de acesso indevido a notas de estudantes:

- **Ativo:** as notas armazenadas pela aplicação.
- **Ameaça:** uma pessoa sem autorização tentando visualizar ou alterar essas notas.
- **Vulnerabilidade:** uma falha no controle de acesso que não verifica corretamente quem pode consultar ou modificar cada registro.
- **Risco:** a possibilidade e as consequências de as notas serem expostas ou alteradas, considerando a chance de a ameaça alcançar a falha e os controles de proteção existentes.

A ameaça não é a vulnerabilidade, e a vulnerabilidade não é o risco. A ameaça pode tentar aproveitar uma vulnerabilidade de um ativo; o risco considera a probabilidade e o impacto desse cenário. Controles podem reduzir a chance ou as consequências, mas não tornam todo risco automaticamente zero.

## Tríade CIA

A sigla CIA vem dos termos em inglês Confidentiality, Integrity e Availability:

- **Confidencialidade:** somente pessoas e sistemas autorizados acessam a informação. Exemplo: dados pessoais de estudantes não ficam visíveis para qualquer pessoa.
- **Integridade:** a informação permanece correta e só é alterada de forma autorizada. Exemplo: uma nota não pode ser modificada por uma conta sem permissão.
- **Disponibilidade:** sistemas e informações ficam acessíveis quando necessários. Exemplo: estudantes conseguem consultar o conteúdo de um curso durante o período de estudo.

Uma mesma falha pode afetar mais de um desses objetivos. O impacto depende do ativo, do cenário e das proteções existentes.

## Princípios de proteção

### Princípio do menor privilégio

Cada pessoa, aplicativo ou serviço deve receber somente as permissões necessárias para realizar sua tarefa, pelo tempo necessário. Por exemplo, um processo que só precisa consultar registros não deve receber permissão para administrar todo o banco de dados.

Isso limita o impacto de erros e de contas comprometidas. As permissões também precisam ser revistas quando as responsabilidades mudam.

### Defesa em profundidade

Defesa em profundidade combina controles em camadas, em vez de depender de uma única proteção. Uma aplicação pode, por exemplo, usar autenticação, autorização por função, atualizações, registros de auditoria e cópias de segurança.

Se uma camada falhar, as outras ainda podem reduzir a chance ou o impacto de um incidente. As camadas devem se complementar; repetir o mesmo controle não substitui uma estratégia adequada.

## Atualizações e gerenciamento de vulnerabilidades

Gerenciar vulnerabilidades é um processo contínuo para conhecer os sistemas, identificar fraquezas, avaliar o risco e tratar os problemas com prioridade. Um fluxo básico pode incluir:

1. Manter inventário de aplicações, dispositivos e dependências.
2. Acompanhar avisos de segurança e atualizações dos fornecedores e projetos utilizados.
3. Avaliar quais ativos são afetados, a exposição, os controles e o possível impacto.
4. Priorizar e planejar as correções de acordo com o risco e a urgência.
5. Testar atualizações em ambiente controlado, quando possível, antes de aplicá-las nos sistemas de uso.
6. Confirmar que a atualização foi aplicada e que o sistema continua funcionando como esperado.
7. Registrar decisões, exceções e riscos que ainda precisam ser tratados.

Atualizar é importante, mas uma atualização precisa ser adequada ao sistema e verificada. Quando não for possível corrigir imediatamente, outras medidas podem reduzir temporariamente a exposição; isso não elimina a necessidade de tratar a vulnerabilidade.

## Boas práticas de segurança

- Use autenticação adequada e verifique autorização em cada operação protegida; estar autenticado não significa poder acessar tudo.
- Aplique o princípio do menor privilégio a usuários, processos e serviços.
- Armazene senhas com mecanismos próprios para senhas e não coloque credenciais ou tokens diretamente no código-fonte.
- Separe dados de entrada da estrutura de comandos. Por exemplo, use consultas SQL parametrizadas em vez de montar comandos com concatenação de entradas.
- Valide entradas conforme o formato esperado e codifique saídas de acordo com o contexto em que serão apresentadas.
- Mantenha dependências e plataformas atualizadas e acompanhe avisos relevantes.
- Use configurações seguras por padrão, mensagens de erro que não revelem dados sensíveis e registros que não armazenem senhas ou tokens.
- Faça cópias de segurança e verifique periodicamente se é possível restaurá-las.
- Revise mudanças e inclua testes que cubram permissões, tratamento de erros e comportamentos importantes.

Nenhuma prática isolada resolve todos os riscos. As medidas devem ser escolhidas conforme os dados, as pessoas usuárias e o funcionamento do sistema.

## Exemplos didáticos

### Desenvolvimento de software

Uma consulta montada juntando texto SQL e valores recebidos pode fazer com que dados sejam interpretados como parte do comando. Consultas parametrizadas mantêm a instrução e os valores separados. A análise e os testes devem usar dados fictícios em código próprio ou autorizado.

Outro exemplo é um serviço que precisa consultar uma tabela, mas recebe permissões administrativas sobre todo o banco. Aplicar o menor privilégio reduz o alcance de um erro ou de um comprometimento desse serviço.

### Laboratórios autorizados

Um laboratório educacional deve ter escopo definido, ambiente isolado e dados fictícios. O estudante pode examinar o código, compreender as proteções e validar comportamentos em sistemas que controla ou para os quais tem autorização explícita.

Não use laboratórios como justificativa para testar sistemas de terceiros. Antes de qualquer teste dinâmico, confirme a autorização, o alvo permitido e os limites da atividade. Quando a proposta for apenas entender um conceito, prefira exemplos de código e análise estática.

## Como o agente ajuda

O agente adapta a explicação ao nível do estudante, usa exemplos pequenos e ajuda a relacionar conceitos a decisões concretas de desenvolvimento. Deve estimular o raciocínio, não tratar segurança como uma lista de respostas prontas.

Quando o estudante pedir uma análise estruturada de vulnerabilidade, use a skill `skills/vulnerability-analysis/SKILL.md`. Para recomendar experiências educacionais da DIO, cite nomes específicos somente quando confirmados; caso contrário, indique o tipo de experiência e oriente a pessoa a verificar a plataforma.

## Resumo rápido

| Conceito | Em uma frase |
|----------|--------------|
| Ativo | Algo de valor que precisa ser protegido. |
| Ameaça | Situação, evento ou agente capaz de causar dano a um ativo. |
| Vulnerabilidade | Fraqueza que pode contribuir para um incidente. |
| Risco | Possibilidade e impacto de uma consequência negativa no contexto. |
| Confidencialidade | Acesso à informação somente por pessoas autorizadas. |
| Integridade | Informação correta e alterada somente de forma autorizada. |
| Disponibilidade | Acesso a sistemas e informações quando necessário. |
| Menor privilégio | Cada pessoa ou componente recebe apenas as permissões necessárias. |
| Defesa em profundidade | Camadas complementares reduzem dependência de uma única proteção. |

## Lembre-se

- Ameaça, vulnerabilidade, ativo e risco são conceitos relacionados, mas não sinônimos.
- O risco depende do contexto, da probabilidade, do impacto e dos controles existentes.
- Segurança é um processo contínuo; atualizações e boas práticas reduzem riscos, mas não garantem risco zero.
- Ensine com respeito e clareza. Se houver dúvida sobre autorização, limite a ajuda à análise estática ou peça esclarecimento antes de qualquer teste.
