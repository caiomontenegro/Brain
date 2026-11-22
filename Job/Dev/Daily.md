

# A Fazer:

Atualizar o brag documment e apontar:
Alta disponibilidades (Casos de remoção do "Banco Digital" Hora extra e presença em dia de folga)

Pagespeed da página Bolix
- Fotos do hero
- swiper
- Tag manager precisa esperar pra rodar

simular um deploy para testar pagespeed.
run preview no final dockerfile
make run command="npm run build:testing"

glpat-ypH_1Aquv1L8slyPnZE7Om86MQp1OmI2CA.01.0y053moyc




# Daily:

Fizemos deploy do Conta Digital
Coleta de evidencias e encerramento.
Checkpoint do Marketing com Felipe
VM pessoal do MKT
Falha na autenticação do CNPJ
Deploy
Regulatória de remoção de termo Bank.




Em prod encontramos um novo detalhe de ajuste 
Retomei a atividade de migração do Strapi 5. 
Validei uma tarefa do Marcio do ajuste do Conta Digital.


resolver o MR - https://gitlab.interno.testegerencianet.com.br/marketing/portal-frontend/-/merge_requests/1187


1 - @diego.geronymo solicitou uma nova tarefa a respeito de rota user no MS-Marketing
2 - Nova tarefa regulatória de remoção do termo BANK ( Em mapeamento )
3 - Home do portal será adiada? Ainda não recebemos nenhuma documentação, como estipular um prazo dessa forma?
4 - Acionamento do @Leonardo Silva do portal-backend forçando Cluster.
5 - Instalação VM do pessoal do MKT




# Script de planejamento:

📋 Nome da tarefa
[data de início prevista]
Objetivo: uma linha descrevendo o que será feito e por quê
⏱ Estimativa total: X dias úteis — entrega em DD/MM
Etapas:
1. etapa — estimativa, ex: 4h
2. etapa — estimativa
3. etapa — estimativa
🔗 Dependências:
• o que precisa estar pronto antes — ex: acesso ao ambiente, definição de um requisito, outro time liberar algo
• (nenhuma, se for o caso)
⚠️ Riscos:
• risco → mitigação: o que você fará se acontecer
• (nenhum identificado, se for o caso)
🙋 Suporte esperado da liderança:
• ex: validação do critério de aceite antes de começar, ou "nenhum por enquanto"





**Tabela** 

**`redirects`**

 **— migração Strapi 4 → 5**

O Strapi 5, ao iniciar, adicionou 3 colunas novas à tabela existente:

**document_id** - obrigatória para o Strapi 5 reconhecer os registros
**locale** - não precisa de ação
**published_at** (datetime) — depende do draftAndPublish


No deploy, a infra precisa rodar:

```sql
UPDATE redirects SET document_id = UUID() WHERE document_id IS NULL;
```

se na collection draftAndPublish: true, também:

```sql
UPDATE redirects SET published_at = NOW() WHERE published_at IS NULL;
```


No caso atual, draftAndPublish: false, então só o primeiro comando é necessário.

