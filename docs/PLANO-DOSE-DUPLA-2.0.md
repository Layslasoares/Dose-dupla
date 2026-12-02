# Dose Dupla 2.0 — Documento Mestre do Produto

**Status:** planejamento inicial  
**Objetivo:** reconstruir o Dose Dupla em um novo projeto, preservando integralmente as funções do aplicativo original e incorporando as melhorias já discutidas.  
**Regra de segurança do projeto:** o aplicativo original deve permanecer intacto. O desenvolvimento do 2.0 acontece em branch/projeto separado; nenhuma alteração será feita na versão original sem autorização explícita.

---

## 1. Visão do produto

O Dose Dupla é um aplicativo mobile-first de organização da rotina de famílias com bebês, começando pela maternidade gemelar. Deve ajudar a mãe ou cuidador a registrar os cuidados com rapidez, consultar o histórico e acompanhar cada criança separadamente, sem tornar a rotina mais complicada.

Princípios de experiência:
- Fácil de entender, inclusive para quem não tem familiaridade com tecnologia.
- Poucos toques para registrar uma atividade; controles confortáveis para uso com uma mão.
- Identificação clara de cada bebê e opção “Os dois” quando fizer sentido.
- Informações organizadas por criança e em uma visão conjunta.
- Linguagem acolhedora, simples e sem julgamentos.
- Funcionar de forma confiável em celular, inclusive em condições de conexão instável.
- Não substituir orientação médica nem calcular ou recomendar tratamentos.

## 2. Funcionalidades que já existem no aplicativo original — preservar

### 2.1 Início
- Tela inicial com identificação Dose Dupla e apresentação dos bebês.
- Atalhos para os módulos de cuidado.
- Área de últimos registros.
- Navegação inferior para Início, Histórico e Ajustes.

### 2.2 Mamadas / Hora do Mama
- Escolher qual bebê vai mamar.
- Registrar data e horário.
- Registrar somente a quantidade efetivamente consumida em ml. A quantidade preparada não será solicitada, pois foi considerada desnecessária.
- Histórico de mamadas com filtro por bebê e visão conjunta.
- Após concluir a mamada de um bebê, oferecer um atalho opcional e visível para iniciar o registro do outro bebê.
- Esse atalho nunca será obrigatório: a mãe poderá ignorá-lo e registrar o outro bebê somente quando ele realmente mamar, mesmo que seja muitos minutos depois.
- Cada bebê terá seu próprio horário e sua própria quantidade consumida; os registros não serão vinculados como se precisassem acontecer juntos.
- **Salvamento automático como rascunho:** enquanto a mãe preenche uma mamada, o aplicativo salva automaticamente as informações já inseridas, sem exigir que ela aperte um botão.
- Se a mãe precisar interromper o registro para atender o outro bebê ou resolver algo, poderá voltar e continuar de onde parou.
- O rascunho deve permanecer identificado para evitar confusão entre Rodrigo e Rafael e não pode ser confundido com uma mamada já concluída.
- Melhorar o fluxo para começar diretamente o registro, sem etapas desnecessárias.
- Validar que a quantidade consumida seja um valor numérico válido.
- Manter registros individuais: o que Rodrigo consumiu e o que Rafael consumiu não deve ser confundido.

### 2.3 Fraldas
- Selecionar Rodrigo, Rafael ou “Os dois”, quando aplicável.
- Três tipos de registro obrigatórios:
  - **Xixi**
  - **Cocô**
  - **Ambos** (xixi e cocô na mesma fralda)
- Data e horário.
- Campo de observação opcional.
- Histórico de trocas.
- Não remover a opção “Ambos”.

### 2.4 Sono
- Selecionar o bebê.
- Registrar início do sono.
- Registrar término do sono, podendo ficar em aberto para completar depois.
- Histórico de sono.
- Melhorias futuras devem facilitar o cálculo e a visualização da duração, sem perder os horários originais.

### 2.5 Medicações
- Selecionar o bebê.
- Registrar somente o nome do medicamento e o horário, conforme a proposta simples já definida.
- Histórico de medicações.
- O aplicativo organiza registros e lembretes, mas não prescreve, calcula doses nem altera orientações profissionais.

### 2.6 Saúde e consultas
- Selecionar o bebê.
- Registrar consulta ou outro evento de saúde.
- Data e horário.
- Campo de observações.
- Histórico individual e conjunto.

### 2.7 Anotações
- Associar a anotação a Rodrigo, Rafael ou aos dois.
- Texto livre.
- Histórico de anotações.

### 2.8 Histórico geral
- Consultar os registros de todos os módulos.
- Filtrar por tipo de registro.
- Melhorar leitura, busca e filtros.
- Permitir editar ou excluir um registro com confirmação e feedback claro.

### 2.9 Ajustes e temas — preservar
O aplicativo original já oferece seleção de aparência. Essa função deve continuar existindo e ser aprimorada, sem ser removida.

Temas atuais a preservar:
- **Clássico**
- **Azul sereno**
- **Rosa suave**
- **Natural**

Requisitos:
- A mãe escolhe o tema.
- A preferência fica salva e continua aplicada ao reabrir o aplicativo.
- A mudança de tema não altera nem apaga registros.
- Contraste, legibilidade e estados de seleção devem ser acessíveis.
- A estrutura deve permitir novos temas no futuro.
- Não limitar a experiência a uma única cor ou a uma estética infantilizada.

### 2.10 Dados e funcionamento
- O original atualmente guarda registros e tema no armazenamento local do navegador/aparelho.
- O novo produto deve tornar explícito onde os dados ficam, como são protegidos e como podem ser recuperados.
- Não apresentar armazenamento local como se fosse backup ou sincronização.

---

## 3. Melhorias já discutidas para o Dose Dupla 2.0

### 3.1 Central de lembretes
- Criar lembrete com título, data e horário.
- Associar a Rodrigo, Rafael ou aos dois.
- Marcar como concluído.
- Editar e excluir.
- Exibir lembretes pendentes e concluídos.
- Definir claramente se haverá notificações locais/push e quais permissões serão necessárias; não prometer alertas em segundo plano antes de implementar e testar.

### 3.2 Caderneta de vacinação
- Registrar vacina, dose, data, local e bebê.
- Consultar histórico individual e conjunto.
- Editar e excluir registros.
- Planejar campos adicionais úteis sem transformar o módulo em orientação médica.
- Qualquer calendário oficial ou sugestão de datas deverá usar fonte oficial atualizada e ser validado antes de implementação; não inventar esquemas vacinais.

### 3.3 Perfil da mãe / cuidadora
- Campo de nome ou forma de tratamento preferida.
- Personalização da saudação.
- Preferências do aplicativo.
- Não exigir dados pessoais desnecessários.

### 3.4 Fotos individuais das crianças
- Foto de perfil de cada criança.
- Possibilidade de substituir ou remover a foto.
- Tratamento cuidadoso de tamanho, formato, armazenamento e privacidade.
- Evitar perda de fotos ao limpar dados do navegador ou trocar de aparelho.

### 3.5 Edição e exclusão de registros
- Editar registros de todos os módulos.
- Exibir nomes de campos em linguagem simples.
- Pedir confirmação antes de excluir.
- Informar claramente quando a alteração foi salva.
- Evitar exclusão acidental e, se tecnicamente viável, oferecer recuperação/ lixeira.

### 3.6 Arquivo de documentos
- Separar documentos por criança.
- Aceitar tipos de arquivo definidos após avaliação técnica (por exemplo, imagem e PDF).
- Nome/título, categoria, data e observação opcional.
- Visualizar, baixar, substituir e excluir.
- Definir limites de tamanho e política de armazenamento.
- Proteger documentos sensíveis e incluir controles de acesso e backup.

### 3.7 Personalização e perfis familiares
- Permitir configurar nomes das crianças e, futuramente, mais de duas crianças ou outros cuidadores, sem comprometer a simplicidade inicial.
- Avaliar perfis flexíveis de família como evolução, não como requisito para a primeira versão funcional.

### 3.8 Comandos de voz
- Considerar comandos de voz para iniciar registros ou preencher informações simples.
- Só incluir após avaliar precisão em português, ruído, privacidade e confirmação antes de salvar.
- Deve existir sempre uma alternativa manual.

---

## 4. Ideias de evolução futura — não confundir com a primeira entrega

Estas ideias já foram mencionadas como possibilidades para a evolução do produto, mas não devem atrasar a construção de uma primeira versão estável:
- Biblioteca de conteúdos e orientações confiáveis para famílias.
- Comunidade de mães e cuidadores.
- Conversas, encontros ou eventos.
- Expansão para outros perfis de famílias e necessidades de cuidado.
- Novos produtos da família Dose Dupla.

Cada uma dessas frentes precisa de descoberta, validação de utilidade, moderação, privacidade e planejamento próprios antes de entrar no aplicativo.

---

## 5. Requisitos transversais indispensáveis

### Usabilidade
- Interface pensada primeiro para celular.
- Botões grandes, textos claros e navegação consistente.
- Ações principais acessíveis com poucos toques.
- Mensagens de erro que expliquem como corrigir.
- Estados vazios que expliquem o que fazer.
- Confirmação para ações destrutivas.
- Acessibilidade: contraste, tamanho de texto, foco e rótulos.

### Dados, segurança e privacidade
- Definir arquitetura de armazenamento antes de construir.
- Avaliar conta/autenticação, sincronização entre aparelhos, criptografia, backup e restauração.
- Separar dados de cada família e impedir acesso entre usuários.
- Coletar apenas o necessário.
- Explicar permissões e uso de dados em linguagem simples.
- Ter política de privacidade e termos adequados antes de disponibilizar publicamente.
- Planejar exportação dos dados e exclusão da conta/dados.
- Testar recuperação após troca ou perda do aparelho.
- Não armazenar arquivos sensíveis em formato público ou em links sem proteção.

### Confiabilidade e qualidade
- Testar cada botão e cada fluxo em aparelho real.
- Testar registros, filtros, edição, exclusão, datas, horários e estados vazios.
- Testar com Rodrigo e Rafael como perfis de exemplo, incluindo visão individual e conjunta.
- Testar atualização do aplicativo sem apagar dados.
- Ter cópias de segurança do código e um ambiente de teste separado da versão original.
- Corrigir erros antes de publicar; não considerar “arquivo criado” como sinônimo de “aplicativo testado”.

---

## 6. Proposta de organização das telas

1. **Início:** atalhos para os módulos, últimos registros e lembretes próximos.
2. **Mamadas:** iniciar mamada, selecionar bebê, quantidade consumida, salvamento automático de rascunho e histórico.
3. **Fraldas:** bebê, Xixi/Cocô/Ambos, horário, observação e histórico.
4. **Sono:** início, término, duração e histórico.
5. **Medicações:** bebê, nome do remédio, horário e histórico.
6. **Saúde e consultas:** bebê, tipo de registro, data/hora, observações e histórico.
7. **Anotações:** criança(s), texto e histórico.
8. **Lembretes:** pendentes, concluídos, criar/editar.
9. **Vacinas:** caderneta individual, adicionar dose e histórico.
10. **Histórico geral:** filtros, busca, edição e exclusão.
11. **Documentos:** arquivos por criança.
12. **Perfil:** nome da mãe/cuidadora e dados configuráveis da família.
13. **Ajustes:** temas, preferências, dados, backup, privacidade e ajuda.

A navegação final será definida por protótipo antes da programação.

---

## 7. Etapas de trabalho

### Etapa 1 — Fechar requisitos
Revisar este documento com a usuária, confirmar campos e comportamentos de cada módulo e registrar decisões.

### Etapa 2 — Desenhar a experiência
Criar mapa de telas e fluxos; validar especialmente Mamadas, Fraldas e Histórico.

### Etapa 3 — Definir arquitetura
Escolher tecnologia e estratégia de dados, segurança, sincronização e backup antes de escrever o aplicativo.

### Etapa 4 — Construir uma base funcional
Implementar navegação, perfis das crianças, temas e os módulos originais.

### Etapa 5 — Acrescentar melhorias
Implementar lembretes, vacinas, perfil, fotos, edição/exclusão e documentos.

### Etapa 6 — Testar
Testes técnicos e testes guiados no celular, corrigindo problemas antes de avançar.

### Etapa 7 — Preparar publicação
Revisar segurança, privacidade, backup, acessibilidade, instalação e instruções para as famílias.

---

## 8. Decisões já confirmadas

- O Dose Dupla original será preservado e não será sobrescrito.
- O Dose Dupla 2.0 será um projeto separado, reconstruído de forma organizada.
- O novo aplicativo manterá todas as funcionalidades do original.
- Fraldas terá obrigatoriamente as opções **Xixi, Cocô e Ambos**.
- O campo de observação de fraldas será mantido como opcional.
- Hora do Mama terá fluxo simplificado e salvamento automático como rascunho, permitindo interromper e continuar um registro sem perder os dados preenchidos; não será necessário apertar um botão para pausar.
- Será registrada somente a quantidade consumida, individualmente para cada bebê; não haverá campo de quantidade preparada.
- Ao concluir uma mamada, o atalho para registrar o outro bebê será opcional; os bebês podem mamar em horários diferentes e independentes.
- As configurações de temas do original serão mantidas: Clássico, Azul sereno, Rosa suave e Natural.
- O projeto deve priorizar facilidade de uso no celular.

## 9. Pontos para confirmar antes da programação

Este documento é a base inicial e não presume decisões ainda não tomadas. Antes de codificar, confirmar:
- Se os nomes Rodrigo e Rafael serão os nomes iniciais editáveis ou se o app já começará com cadastro de crianças.
- Se “Os dois” deve estar disponível em cada módulo ou apenas nos módulos em que fizer sentido.
- Quais campos exatos cada módulo deve ter além dos já identificados.
- Como os lembretes devem avisar a mãe (dentro do app, notificação do celular ou ambos).
- Se o produto inicial exigirá conta e sincronização ou se haverá modo local com backup seguro.
- Limites de tamanho e formatos para fotos e documentos.
- Quais funções entram na primeira publicação e quais ficam para versões futuras.

---

**Próximo passo:** revisar e fechar os requisitos dos módulos, começando pelos cuidados diários, antes de desenhar as telas e iniciar a programação.
