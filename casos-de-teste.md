# Casos de Teste — Ocorrências e Autuações

## CT-001 — Registro de ocorrência em campo sem conexão (Offline / Fila Local)
- **Tipo:** Funcional / Resiliência / Mobile
- **Prioridade:** Alta
- **Pré-condições:** Usuário autenticado no app mobile com perfil operacional ativo e sem conexão com a internet (modo avião ou sem sinal).
- **Passos:**
  1. Acessar o módulo de **Nova Ocorrência**.
  2. Selecionar a natureza da ocorrência, data/hora e localização.
  3. Preencher os campos obrigatórios e adicionar observações.
  4. Acionar a opção **Salvar / Registrar**.
- **Resultado Esperado:** O aplicativo salva o registro localmente em fila pendente, exibe aviso claro de que será sincronizado assim que a conexão retornar e mantém o registro visível na lista local sem perda de dados.

## CT-002 — Sincronização automática ao restabelecer a rede
- **Tipo:** Funcional / Integração
- **Prioridade:** Alta
- **Pré-condições:** Existir ao menos uma ocorrência pendente na fila local do dispositivo mobile (CT-001).
- **Passos:**
  1. Reativar a conexão de dados móveis ou Wi-Fi no dispositivo.
  2. Aguardar a rotina de sincronização automática ou acionar a sincronização manual.
  3. Consultar o status da ocorrência no app e no painel web de gestão.
- **Resultado Esperado:** O registro é enviado sem duplicidade, o status muda para sincronizado/registrado e os dados exibidos na web correspondem exatamente ao que foi preenchido no mobile.

## CT-003 — Validação de campos obrigatórios e formato de placa/identificador
- **Tipo:** Funcional / Usabilidade (UX)
- **Prioridade:** Média
- **Pré-condições:** Tela de cadastro de autuação aberta no aplicativo ou sistema web.
- **Passos:**
  1. Deixar um campo obrigatório em branco ou inserir placa/identificador em formato inválido.
  2. Tentar avançar ou salvar o registro.
- **Resultado Esperado:** O sistema bloqueia o envio, destaca os campos inválidos/pendentes e apresenta mensagem de orientação clara ao usuário.

## CT-004 — Consulta e filtro de ocorrências no painel web
- **Tipo:** Funcional / Regressão
- **Prioridade:** Média
- **Pré-condições:** Usuário autenticado no painel web com ocorrências cadastradas em diferentes datas e status.
- **Passos:**
  1. Acessar a tela de consulta de ocorrências.
  2. Aplicar filtros por período, status e identificador/protocolo.
  3. Abrir o detalhamento de uma ocorrência retornada.
- **Resultado Esperado:** Apenas os registros compatíveis com os filtros são exibidos, com paginação funcional e informações completas sem erro de carregamento.
