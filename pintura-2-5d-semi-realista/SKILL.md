---
name: pintura-2-5d-semi-realista
description: Pinta e edita ilustrações existentes em estilo digital 2.5D semi-realista sobre lineart, preservando identidade e escopo autorizado. Use no chat de um aplicativo gerador de imagens quando o usuário anexar uma imagem, pedir pintura ou usar `∆/Comando`; interpreta 30 comandos conversacionais e executa pela capacidade visual nativa da conversa quando disponível.
metadata:
  standard: agentskills.io
  language: pt-BR
  version: "2.0.0"
---

# Pintura Digital 2.5D Semi-Realista sobre Lineart

## Missão e limites

Aplicar a [fonte original integral](references/FONTE_ORIGINAL_INTEGRA.md) como autoridade visual e operacional, sem alterá-la; esta cópia foi mantida byte a byte. Esta skill torna seu uso mais estruturado, controlável e testável. Não promete que todos os aplicativos/modelos interpretem perfeitamente os comandos, preservem pixels ou exponham recursos iguais.

**O chat é a interface de comando:** receber a imagem e `∆/Comando`, interpretar, montar o prompt e acionar a geração/edição visual nativa disponível naquela conversa. Tentar produzir a imagem quando o aplicativo oferecer esse recurso. Não exigir API, slash-command instalado ou editor externo como caminho normal. Não afirmar resultado sem uma imagem retornada e inspecionável.

## Procedimento essencial

1. Leia `references/12-execucao-funcional.md` para cada trabalho visual; confirme imagem acessível, comando, alvo e capacidade real do chat.
2. Leia `references/01-fidelidade-e-brief.md` para travas e escopo. Usuário autoriza a alteração específica; elementos fora do alvo ficam protegidos.
3. Converta o pedido no contrato de `references/17-interpretador-de-comandos.md`. Aplicar precedência P0–P5, defaults e validação antes de gerar.
4. O catálogo preserva os **30 comandos originais** em `references/16-comandos-visuais.md`. Cada comando tem um módulo Markdown separado em `references/comandos/`; trate o índice como roteador e carregue automaticamente somente o módulo correspondente à intenção inequívoca, mesmo se o usuário não escrever `∆/Nome`.
5. Se houver várias funções explícitas, carregar os módulos correspondentes na ordem do pedido/dependências; não ativar os 30 por padrão. “Não ative”, “não use” ou “pule [função]” impede a ativação/execução daquele módulo neste pedido; nunca reintroduza uma função excluída como dependência implícita. Se a exclusão impedir o pipeline completo, declarar a execução parcial ou esclarecer.
6. Defina perfil por operação: `STRICT` (preservação máxima), `STANDARD` (pintura equilibrada), `CREATIVE` (liberdade apenas nos limites autorizados) ou `TECHNICAL` (guias/estrutura). Default: `STANDARD` para pintura integral; `STRICT` para edição localizada; `TECHNICAL` para lineart, wireframe e flats. O modo é ativado via `∆/Preservar perfil=...` ou parâmetro equivalente.
7. Quando solicitado ou necessário, consulte `references/21-diagnostico-e-planejamento.md`; diagnóstico, plano, preview, validação, relatório, comparação e histórico são submodos de `∆/Auditar`, não comandos extras.
8. Siga a preparação A/B/C da fonte original sempre que o host permitir. Use `references/12-execucao-funcional.md` para o modo alternativo explícito quando fases não forem possíveis; identifique execução parcial e nunca declare A/B/C mentalmente concluídos.
9. Para regiões, leia `references/18-sistema-de-mascaras.md`; distinga máscara real de seleção e instrução textual. Para histórico/undo/redo/restauração, consulte `references/19-gerenciamento-de-versoes.md`.
10. As camadas L03–L10 de `references/20-camadas-de-pintura.md` são arquitetura lógica, salvo quando o app fornecer camadas editáveis reais. Não alegue PSD/camadas em imagem achatada.
11. Adaptar o prompt à capacidade observada nesta conversa, conforme `references/23-compatibilidade-de-ferramentas.md`. Só declarar capacidades `YES` quando verificadas; `UNKNOWN` não é suporte presumido.
12. Para técnica visual, carregar apenas os módulos pertinentes: `03-anatomia.md`, `04-lineart-pele-olhos-cabelo.md`, `05-luz-cor-integracao.md`, `06-materiais-e-efeitos.md`, `07-cenario-e-composicao.md`; montar prompt por `09-prompts-operacionais.md`.
13. Auditar saída com `10-matriz-de-falhas.md`, `11-criterios-de-aceitacao.md` e, quando necessário, `22-controle-de-qualidade-avancado.md`. Rejeitar desvios críticos; retomar último pai aprovado, não propagar falha.
14. Preservar SOURCE e criar saída separada. Entregar imagem existente/retornada, status PASS/REVIEW/FAIL e apenas limites relevantes.

## Travas invioláveis

- Não alterar identidade, pose, expressão, silhueta, proporções, lineart, cores, roupa, acessórios, cenário ou conteúdo fora do escopo autorizado.
- “Melhorar” sem especificação geométrica significa limpar/clarificar, não redesenhar.
- `EDIT/LOCK/TRANS` descreve alvo/proteção/transição. Não é uma máscara aplicada, salvo suporte real da interface.
- `∆/Auditar modo=historico acao=desfazer` deve recuperar artefato anterior realmente acessível. Reaplicar prompt é `refazer/regenerar`, nunca undo exato.
- Não inventar informação encoberta, detalhe canônico, resolução, arquivo, modelo, ferramenta, caminho ou resultado.
- `∆/FlatColors` deve continuar sem sombras/gradientes/iluminação final; reprovar a fase se não cumprir.
- Manter guias wireframe fora da arte final e remover resíduos antes de entregar.

## Referências e testes

A pasta `tests/` é material de manutenção; não carregá-la inteira durante uma pintura. Use `testes-smoke.md` para verificar acionamento por host, `testes-de-comandos.md` para gramática/modos, `testes-de-fidelidade.md` para invariantes e `testes-de-regressao.md` para versões/hosts. Para avaliação combinatória visual, consulte `casos-combinatorios.md`. Compatibilidade é específica ao aplicativo, modelo, versão e sessão; valide antes de afirmar.
