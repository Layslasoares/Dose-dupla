# Dose Dupla 2.0 — Especificação de Construção

**Tipo de documento:** especificação funcional e técnica para implementação  
**Status:** pronto para orientar a primeira construção e os testes  
**Projeto:** branch dose-dupla-2.0-planejamento do repositório Layslasoares/Dose-dupla  
**Regra inegociável:** não alterar a branch main nem sobrescrever o aplicativo original. Toda implementação e teste do 2.0 devem ocorrer em ambiente separado.

---

## 1. Instrução principal para quem for construir o aplicativo

Construa um aplicativo web mobile-first instalável (PWA), em português do Brasil, chamado **Dose Dupla 2.0**, voltado à organização da rotina de famílias com bebês, começando pela maternidade gemelar.

O novo aplicativo deve:
1. Reproduzir e preservar as funções úteis do Dose Dupla original.
2. Corrigir e simplificar o fluxo de mamadas conforme as decisões deste documento.
3. Acrescentar os módulos e melhorias especificados abaixo.
4. Ser realmente funcional: todos os botões, formulários, filtros, salvamentos, edição, exclusão e navegação devem operar. Não criar botões decorativos ou ações simuladas.
5. Priorizar o uso em celular Android, com telas responsivas, botões confortáveis e uso com uma mão.
6. Manter a versão original intacta. Não publicar o 2.0 como substituto do original antes da aprovação da usuária.

Não invente funcionalidades, dados, recomendações médicas ou integrações. Quando algo depender de serviço externo ou permissão do aparelho, explique a limitação e ofereça alternativa funcional.

## 2. Escopo da primeira versão funcional

### Incluído na construção
- Início e navegação.
- Perfis das crianças, com nomes editáveis.
- Mamadas / Hora do Mama.
- Fraldas.
- Sono.
- Medicações.
- Saúde e consultas.
- Anotações.
- Histórico geral e histórico específico de mamadas.
- Resumo diário de mamadas por criança e visão dos registros individuais.
- Temas: Clássico, Azul sereno, Rosa suave e Natural.
- Central de lembretes.
- Caderneta de vacinação.
- Perfil da mãe/cuidadora.
- Fotos individuais das crianças.
- Arquivo de documentos por criança.
- Edição e exclusão dos registros.
- Backup e restauração local dos dados, com instruções claras.
- Instalação PWA e funcionamento básico sem conexão após carregamento.

### Fora do primeiro lançamento; reservar espaço para evolução
- Comunidade, chat e rede social.
- Biblioteca editorial de conteúdos.
- Comandos de voz.
- Sincronização entre vários aparelhos e contas familiares na nuvem, até que backend, autenticação, proteção de dados e custos sejam definidos e testados.
- Suporte avançado a famílias com mais de duas crianças ou múltiplos cuidadores. A estrutura de dados deve evitar bloquear essa evolução, mas a primeira interface pode começar com duas crianças configuráveis.

## 3. Identidade, idioma e experiência

- Nome do produto: Dose Dupla 2.0.
- Idioma padrão: português brasileiro (pt-BR).
- Tom acolhedor, claro, respeitoso e sem julgamentos.
- Não infantilizar a interface; visual delicado, organizado e contemporâneo.
- Layout mobile-first, adaptável a telas maiores.
- Botões grandes, áreas de toque confortáveis, campos com rótulos visíveis e mensagens de confirmação.
- Datas e horários exibidos no padrão brasileiro.
- Não usar apenas cor para comunicar estados; combinar cor, texto e ícone.
- Respeitar área segura do celular e navegação por teclado/leitor de tela quando possível.

### Temas obrigatórios
Preservar os quatro temas:
- Clássico
- Azul sereno
- Rosa suave
- Natural

A escolha deve ser persistida. Trocar de tema não pode alterar registros, fotos, documentos ou preferências. Manter contraste e legibilidade em todos os temas.

## 4. Perfis da família

- Na primeira configuração, permitir confirmar ou editar os nomes das duas crianças.
- Os nomes iniciais podem ser Rodrigo e Rafael, mas não devem ficar fixos no código nem ser obrigatórios.
- Cada criança deve ter identificador interno estável, nome e foto opcional.
- Permitir alterar o nome sem perder o histórico já associado à criança.
- Perfil da mãe/cuidadora: nome opcional e preferências básicas. Não exigir dados pessoais que não sejam necessários.
- Nos registros, guardar o identificador da criança, não apenas o texto do nome, para que renomear o perfil não desassocie o histórico.

## 5. Funcionalidades originais que devem continuar existindo

### 5.1 Início
- Saudação e identidade Dose Dupla.
- Mostrar os perfis das crianças.
- Atalhos claros para os módulos de cuidado.
- Área de últimos registros.
- Acesso rápido ao histórico.
- Exibir próximos lembretes, se houver.
- Navegação principal simples: Início, Histórico e Ajustes; os novos módulos devem ser acessíveis sem sobrecarregar a tela inicial.

### 5.2 Mamadas / Hora do Mama
Este é um dos fluxos mais importantes e deve ser especialmente simples.

**Campos de um registro concluído**
- Criança.
- Data e horário da mamada.
- Quantidade efetivamente consumida em ml.

**Regras**
- Não pedir quantidade preparada. Registrar somente a quantidade consumida.
- Cada criança tem seu próprio registro, horário e quantidade.
- Um bebê pode mamar agora e o outro muitos minutos depois. Nunca presumir que mamam juntos.
- Depois de salvar a mamada de uma criança, oferecer um atalho opcional para iniciar o registro da outra. Esse atalho não é obrigatório e pode ser ignorado.
- Mostrar histórico individual e visão conjunta.
- Mostrar registros individuais e resumo diário por criança, incluindo total de mamadas e total de ml consumidos no dia selecionado.
- Permitir filtrar por criança e por período/data.
- Validar quantidade numérica não negativa. Não impor que uma criança tenha de consumir o mesmo volume da outra.

**Rascunho com salvamento automático**
- Enquanto a mãe preenche o formulário, salvar automaticamente os campos como rascunho.
- Se ela sair da tela, trocar de módulo, bloquear o celular ou precisar atender o outro bebê, o rascunho deve permanecer.
- Ao voltar ao módulo, oferecer continuar o rascunho, claramente identificado com o nome da criança e horário iniciado.
- O rascunho não aparece como mamada concluída no histórico nem entra nos totais.
- Permitir descartar um rascunho com confirmação.
- Não exigir botão “pausar”; o salvamento é automático.
- Evitar que um rascunho de Rodrigo seja confundido com um de Rafael. Suportar rascunho independente por criança.

### 5.3 Fraldas
- Selecionar a criança.
- Tipos obrigatórios: **Xixi**, **Cocô** e **Ambos** (xixi e cocô na mesma fralda).
- Data e horário, preenchidos inicialmente com o momento atual e editáveis.
- Observação opcional.
- Histórico de fraldas com identificação da criança.
- Manter os três tipos como opções separadas e claramente identificadas.

### 5.4 Sono
- Selecionar a criança.
- Data/hora de início do sono.
- Data/hora de término, opcional para permitir completar depois.
- Exibir duração quando início e fim estiverem preenchidos.
- Histórico individual e conjunto.
- Permitir concluir/editar um período de sono que ficou aberto.

### 5.5 Medicações
- Selecionar a criança.
- Nome do medicamento.
- Horário.
- Não acrescentar campos de dose, quantidade, frequência ou prescrição ao registro simples definido pela usuária.
- Histórico.
- O aplicativo não calcula doses, não recomenda medicamentos e não substitui orientação profissional.

### 5.6 Saúde e consultas
- Selecionar a criança.
- Nome/tipo do evento (por exemplo, consulta pediátrica).
- Data e horário.
- Observações.
- Histórico individual e conjunto.

### 5.7 Anotações
- Associar a anotação a uma criança ou a “Os dois”.
- Texto livre.
- Data de criação.
- Histórico, edição e exclusão.

### 5.8 Histórico geral
- Reunir registros de todos os módulos em ordem cronológica.
- Filtrar por tipo de registro, criança e período.
- Exibir detalhes relevantes de cada registro.
- Permitir editar e excluir cada item.
- Pedir confirmação antes de excluir.
- Atualizar os históricos e resumos depois de qualquer alteração.
- A ação de apagar todos os dados deve ficar protegida em Ajustes, com confirmação explícita e aviso de irreversibilidade.

### 5.9 Ajustes
- Seleção dos quatro temas.
- Gestão dos nomes/perfis das crianças.
- Perfil da mãe/cuidadora.
- Backup, restauração e exportação.
- Informações sobre armazenamento e privacidade.
- Ajuda e informações da versão.

## 6. Novos módulos e melhorias

### 6.1 Central de lembretes
- Criar lembrete com título, data, horário e associação a uma criança ou “Os dois”.
- Listas de lembretes pendentes e concluídos.
- Marcar como concluído, editar e excluir.
- Ordenar próximos lembretes por data e hora.
- Permitir lembretes sem criança associada quando forem gerais.
- Notificações do aparelho só podem ser consideradas concluídas depois de implementadas e testadas em Android/PWA, inclusive com aplicativo fechado. Se o navegador ou sistema não oferecer suporte confiável, mostrar lembrete dentro do app e explicar a limitação. Nunca prometer notificação garantida sem teste real.

### 6.2 Caderneta de vacinação
- Registrar criança, nome da vacina, dose, data de aplicação, local e observação opcional.
- Histórico por criança e visão conjunta.
- Editar e excluir.
- Não inventar datas de próximas doses nem esquemas vacinais.
- Se futuramente houver calendário ou sugestões, usar fontes oficiais atualizadas e indicar a fonte e a data de consulta.

### 6.3 Fotos das crianças
- Adicionar, substituir e remover foto individual.
- Mostrar imagem junto ao perfil da criança.
- Validar formato e tamanho antes de salvar.
- Guardar de modo privado no armazenamento do aplicativo; não gerar links públicos.
- Fotos não podem desaparecer ao navegar ou atualizar a tela.

### 6.4 Arquivo de documentos
- Organizar documentos por criança e permitir documentos gerais da família quando fizer sentido.
- Para cada arquivo: título, categoria, data e observação opcional.
- Suportar PDF e imagens nos formatos definidos pela implementação.
- Visualizar, baixar/exportar, substituir e excluir.
- Mostrar nome e tipo do arquivo.
- Definir limite de tamanho e informar antes de salvar.
- Não disponibilizar arquivos por URLs públicas.

### 6.5 Edição e exclusão
- Disponíveis nos registros de todos os módulos.
- Formulário de edição deve carregar os dados atuais.
- Após salvar, atualizar histórico, resumo e tela relacionada.
- Confirmar exclusão e informar que foi concluída.
- Não permitir que um erro ao editar apague o registro original.

## 7. Armazenamento, privacidade e backup

### Primeira versão de teste
- Adotar arquitetura local-first, sem exigir conta para testar.
- Usar armazenamento estruturado do navegador (preferencialmente IndexedDB) para registros, preferências, fotos e documentos.
- Não usar apenas localStorage para arquivos binários ou para todos os dados do aplicativo.
- O aplicativo deve funcionar sem conexão depois de instalado/carregado, dentro dos limites da PWA.
- Implementar exportação de backup em arquivo e restauração a partir de backup.
- O backup deve incluir registros, perfis, preferências, fotos e documentos, ou informar claramente o que não está incluído.
- Validar arquivo de backup antes de restaurar; não substituir dados existentes silenciosamente.
- Exibir aviso claro: armazenamento apenas no aparelho não é sincronização nem garantia contra perda do aparelho, limpeza do navegador ou falha do dispositivo.

### Antes de disponibilizar publicamente
- Definir autenticação e sincronização segura se houver conta.
- Isolar os dados de cada família.
- Definir criptografia, política de retenção, exclusão, exportação e recuperação.
- Publicar política de privacidade e termos adequados.
- Revisar requisitos legais aplicáveis à proteção de dados pessoais e dados de crianças.
- Não lançar armazenamento de documentos/fotos sensíveis sem proteção adequada e testes de segurança.
- Não coletar localização, contatos ou outros dados sem necessidade e consentimento.

## 8. Modelo de dados sugerido

Usar identificadores únicos estáveis e datas em formato ISO 8601. Todos os registros devem conter id, createdAt e updatedAt.

Entidades mínimas:
- **Child:** id, name, photo (referência/arquivo opcional), createdAt, updatedAt.
- **CaregiverProfile:** name opcional, preferences.
- **FeedingRecord:** id, childId, fedAt, consumedMl, createdAt, updatedAt.
- **FeedingDraft:** id, childId, fedAt, consumedMl parcial, updatedAt.
- **DiaperRecord:** id, childId, kind (Xixi/Cocô/Ambos), occurredAt, note opcional.
- **SleepRecord:** id, childId, startedAt, endedAt opcional.
- **MedicationRecord:** id, childId, medicationName, time.
- **HealthRecord:** id, childId, title, occurredAt, notes opcional.
- **NoteRecord:** id, childId ou escopo “Os dois”, text, createdAt, updatedAt.
- **Reminder:** id, childId opcional/escopo geral, title, dueAt, completedAt opcional.
- **VaccineRecord:** id, childId, vaccineName, dose, appliedAt, location opcional, notes opcional.
- **DocumentRecord:** id, childId ou escopo família, title, category, documentDate, file reference, mimeType, size, note opcional.
- **AppPreferences:** theme, nomes/configurações e preferências necessárias.

Os nomes das crianças devem ser configuráveis; não codificar regras dependentes dos nomes Rodrigo/Rafael. Tratar corretamente fuso horário local e datas.

## 9. Navegação e telas

Construir as seguintes áreas:
1. **Início:** perfis, atalhos, últimos registros e próximos lembretes.
2. **Mamadas:** formulário rápido, rascunhos, atalho opcional para outro bebê, histórico, filtros e resumo diário.
3. **Fraldas:** formulário Xixi/Cocô/Ambos e histórico.
4. **Sono:** início/fim/duração e histórico.
5. **Medicações:** nome/horário e histórico.
6. **Saúde e consultas:** evento/data/observações e histórico.
7. **Anotações:** texto e associação à criança/ambos.
8. **Lembretes:** pendentes, concluídos, criar/editar.
9. **Vacinas:** caderneta individual e histórico.
10. **Documentos:** arquivo por criança/família.
11. **Histórico geral:** busca/filtros/edição/exclusão.
12. **Perfil e Ajustes:** crianças, cuidadora, temas, backup, privacidade e ajuda.

Não colocar todos os módulos em uma tela lotada. Manter atalhos principais visíveis e organizar os demais de forma intuitiva.

## 10. Requisitos técnicos de qualidade

- PWA responsiva, instalável e otimizada para Android.
- Código organizado em módulos; separar interface, regras de negócio e persistência.
- Não depender de serviços pagos para a primeira versão local de teste.
- Service worker com cache versionado e estratégia segura de atualização.
- Atualizar a aplicação sem apagar os dados do usuário.
- Tratar falhas de leitura/escrita com mensagens compreensíveis.
- Evitar duplicação de registros por toques repetidos.
- Não perder dados quando a tela for atualizada ou o celular for bloqueado.
- Confirmar operações de exclusão e restauração.
- Não incluir credenciais, chaves privadas ou dados reais de famílias no repositório.
- Incluir instruções simples para instalar, testar e atualizar.

## 11. Critérios obrigatórios de aceite

A construção só pode ser considerada funcional quando todos estes testes passarem:

1. Abrir o app no celular e navegar entre todas as telas sem erros.
2. Alterar o nome de uma criança e confirmar que os registros antigos continuam ligados ao perfil correto.
3. Iniciar uma mamada, preencher parte dos campos, sair da tela e voltar: o rascunho continua disponível.
4. O rascunho não aparece como mamada concluída nem entra no resumo.
5. Salvar uma mamada de Rodrigo e outra de Rafael em horários diferentes; os registros permanecem separados.
6. O atalho para registrar o outro bebê pode ser ignorado sem bloquear o fluxo.
7. O histórico mostra registros individuais, filtros por criança e resumo diário correto de mamadas/ml.
8. Fraldas permite salvar Xixi, Cocô e Ambos, com horário e observação opcional.
9. Sono permite salvar início sem término e completar o término depois.
10. Medicações permite registrar nome e horário sem campos adicionais obrigatórios.
11. Saúde e consultas e Anotações salvam, exibem, editam e excluem corretamente.
12. Lembretes podem ser criados, concluídos, editados e excluídos; notificações só são anunciadas se testadas.
13. Vacinas podem ser registradas e consultadas por criança.
14. Fotos e documentos permanecem após fechar e reabrir o app.
15. Histórico geral filtra corretamente e alterações atualizam as telas relacionadas.
16. Os quatro temas funcionam e a escolha permanece após reabrir.
17. Backup é exportado e restaurado em teste sem corrupção e sem sobrescrever dados sem aviso.
18. O app funciona offline para as funções locais depois de carregado.
19. Nenhuma ação principal é decorativa ou não funcional.
20. A branch main e a versão original permanecem inalteradas.

## 12. Ordem recomendada de implementação

1. Criar ambiente de desenvolvimento separado na branch do 2.0.
2. Implementar estrutura, navegação, perfis e armazenamento local.
3. Implementar os módulos originais e validar paridade de funções.
4. Implementar novo fluxo de mamadas e seus rascunhos automáticos.
5. Implementar histórico, filtros, resumos, edição e exclusão.
6. Implementar temas e preferências.
7. Implementar lembretes, vacinação, perfil, fotos e documentos.
8. Implementar backup/restauração e modo offline.
9. Testar cada critério de aceite em navegador e aparelho Android.
10. Só depois da aprovação da usuária preparar uma versão de demonstração/instalação.

**Entrega esperada:** aplicativo Dose Dupla 2.0 funcional em ambiente de teste separado, acompanhado de instruções simples de uso e teste. Não declarar pronto nem substituir o original até todos os critérios aplicáveis serem verificados.

---

## 13. Referência ao aplicativo original

O código original na branch main é a referência de identidade e funcionalidades já existentes. Deve ser consultado durante a implementação para preservar o comportamento e a experiência úteis. Não copiar os defeitos conhecidos do fluxo antigo de mamadas: aplicar as decisões atualizadas desta especificação.

**Arquivos originais de referência:** index.html, app.js, style.css, manifest.json e demais arquivos estáticos da branch main.
