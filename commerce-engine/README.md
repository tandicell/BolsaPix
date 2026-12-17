# BolsaPix Commerce Engine — fase inicial
Base: feature/bolsapix-iphone. Sem deploy, pagamentos, reservas reais ou instalação de dependências.
## Auditoria preliminar
Medusa: https://github.com/medusajs/medusa/blob/develop/LICENSE — MIT exceto Enterprise. Mercur: https://github.com/mercurjs/mercur/blob/main/LICENSE — MIT. Seu core 2.5.0 declara Medusa >=2.22.3 <2.24.0 e usa 2.23.2. CRMEB: https://github.com/crmeb/CRMEB/blob/v8.0.0/LICENSE — Apache-2.0, referência apenas. RallyDeals: repositório presumido retornou 404, licença desconhecida; nenhum código incorporado. Freqtrade permanece separado. Preservar avisos e verificar licenças transitivas antes de distribuir.
## Implementação
SmartGroup original, valores inteiros em centavos, margem mínima demo R$300, descontos limitados pelo piso de margem. Participantes e custos fictícios. Não representa cotação real. Adaptador Medusa somente leitura, ainda não conectado ao frontend nem a instância real. Mercur não instalado.
## Teste local
node commerce-engine/smartgroup.test.cjs
python3 -m http.server 8080 --bind 127.0.0.1 --directory commerce-pwa
## Próxima fase
Validar instalação Medusa 2.23.2 + Mercur 2.5.0 em Node >=22.22.0, PostgreSQL 16 e Redis 7. Implementar API autenticada, persistência, estoque, propostas com validade, transações concorrentes, idempotência, autorização e auditoria. Sem credenciais reais. Painel atual é demo público. Nenhum código upstream copiado.