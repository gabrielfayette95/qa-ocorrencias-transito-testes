# Roteiro de Homologação (UAT) — Release de Campo e Gestão

## Objetivo
Validar os fluxos críticos de negócio em ambiente de homologação antes da implantação em produção, garantindo aderência às regras operacionais e estabilidade entre mobile, API/serviços e painel web.

## Checklist de Homologação

1. **Autenticação e Controle de Acesso**
   - [ ] Login válido permite acesso apenas às funcionalidades permitidas ao perfil do usuário.
   - [ ] Usuário bloqueado ou sem permissão recebe tratamento adequado sem expor erros técnicos internos.

2. **Fluxo Operacional em Campo (Mobile)**
   - [ ] Criação e edição de rascunho/registro em campo.
   - [ ] Comportamento em área de sombra / oscilação de sinal.
   - [ ] Encerramento de ocorrência com registro de horário e responsável.

3. **Acompanhamento e Conferência (Web)**
   - [ ] Visualização em tempo hábil das ocorrências e autuações enviadas.
   - [ ] Conferência de campos críticos (datas, status, identificadores e observações) no front-end e no banco de dados.

4. **Critérios de Aprovação para Produção**
   - Nenhum bug **Crítico** ou **Alto** em aberto sem contorno aprovado.
   - Fluxos principais validados sem regressão nas funcionalidades já existentes.
