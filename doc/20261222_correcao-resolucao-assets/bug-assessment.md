# Bug Assessment — correcao-resolucao-assets

## Sintoma
- Relato: consumidores via GitHub package falham ao gerar PDF, inclusive fatura e relatório diário.
- Observado vs esperado: `loadFont/loadSvg` procuram `dist/assets`; esperado: resolver `assets/` no root do pacote ou o `assets/` copiado para a Lambda.

## Reprodução (RED)
- Teste/cenário: geração de PDF em consumidor com `cwd` sem `assets`.
- Comando: `npm test` no `kbr-domain-billing` para `kbr-pdf-fatura-generator.spec.ts` e `ses-fatura-report-sender.spec.ts`.
- Falha observada: `result.isOk() === false` por arquivo de fonte/SVG inexistente.

## Causa raiz
- Confirmada por: assets existem em `node_modules/@kbr/pdf-service/assets`, enquanto `assetsRoot()` compilado resolve `dist/assets`.

## Blast radius e risco
- Consumidores/contratos/dados afetados: todos os consumidores que executam o pacote fora do diretório com assets copiados; sem PII adicional.
- Risco: médio.
- Cabe no fluxo bug? Sim — correção localizável, sem contrato público/IAM/dados/finanças.

## Correção
- Menor mudança proposta: resolver o root em ordem `cwd/assets` → `../assets` relativo a `dist` → erro explícito.
- Arquivos-alvo: `assets-loader.ts`, testes novos.

## Delta no playbook
- Delta: sem mudança de regra — empacotamento interno do pacote, sem alteração de regra ou contrato.

## Verificação
- Sintoma sumiu (RED → GREEN): teste compilado em pacote isolado falhou com `ENOENT ... dist/assets/fonts/Inter-Regular.ttf`; após a correção passou.
- Regressão: `npm run typecheck` e `npm test` → 88 testes passados.
- Guard anti-reincidência: teste copia `dist/assets-loader.js` + root `assets` para um pacote temporário sem `dist/assets` e valida `loadFont`.

