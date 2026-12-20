# GIRO — Controle Financeiro do Entregador

Prévia inicial de um painel para organizar ganhos, despesas e depósitos destinados à compra de uma moto.

## Regras de reserva
- iFood: sugestão de 50% do ganho.
- 99: sugestão de 50% do ganho.
- Litoral: sugestão de 100% do ganho.
- A sugestão não é lançada automaticamente na caixinha: o depósito precisa ser confirmado.

## Executar
Abra `index.html` diretamente no navegador. Não há dependências ou etapa de build nesta versão.

## Estado atual
- Interface responsiva em HTML, CSS e JavaScript puro.
- Registros ficam apenas na memória da sessão e são perdidos ao atualizar a página.
- Valores iniciais (ganhos, despesas e caixinha) são demonstrativos, não dados reais.
- Ainda não há autenticação, banco de dados ou sincronização entre dispositivos.

## Próximas etapas
1. Validar e ajustar a interface.
2. Migrar para React + TypeScript e Tailwind.
3. Implementar Firebase Authentication e Firestore.
4. Adicionar persistência, filtros, relatórios e testes.

## Meta demonstrativa
R$ 23.000,00.
