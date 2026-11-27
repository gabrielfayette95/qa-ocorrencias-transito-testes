# Exemplos de Bug Reports

## BUG-01 — Duplicidade de registro ao sincronizar ocorrência após oscilação de rede
- **Severidade:** Alta
- **Prioridade:** Alta
- **Ambiente:** Homologação | Android 13 | App v2.4.0
- **Resumo:** Registro de ocorrência aparece duplicado após falha momentânea durante a sincronização.
- **Passos para Reproduzir:**
  1. Criar uma ocorrência em modo offline e salvar na fila local.
  2. Ativar a internet e iniciar a sincronização.
  3. Simular queda/oscilação de rede logo após o início do envio e reconectar em seguida.
  4. Verificar a listagem de ocorrências no mobile e no painel web.
- **Resultado Atual:** Duas ocorrências semelhantes são gravadas, gerando ambiguidade na conferência operacional.
- **Resultado Esperado:** O sistema deve controlar o estado da sincronização (idempotência) para que a mesma ocorrência não seja duplicada.
- **Evidências / Observação Técnica:** Capturas de tela da listagem duplicada e conferência de registros na tabela de ocorrências.

## BUG-02 — Filtro por data final não inclui registros do último dia selecionado na Web
- **Severidade:** Média
- **Prioridade:** Média
- **Ambiente:** Homologação | Chrome / Web
- **Resumo:** Ao filtrar ocorrências por intervalo de datas, registros criados no dia final informado não aparecem no resultado.
- **Passos para Reproduzir:**
  1. Acessar a consulta de ocorrências no painel web.
  2. Informar data inicial `01/11/2026` e data final `05/11/2026`.
  3. Clicar em **Buscar**.
- **Resultado Atual:** O sistema retorna registros apenas até `04/11/2026`.
- **Resultado Esperado:** O filtro deve considerar o dia `05/11/2026` por completo (até o fim do dia).
