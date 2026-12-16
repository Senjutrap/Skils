---
name: pintura-2-5d-semi-realista
description: Pinta e edita ilustrações existentes em estilo digital 2.5D semi-realista sobre lineart, preservando identidade e escopo autorizado. Use no chat de um aplicativo gerador de imagens quando o usuário anexar uma imagem, pedir pintura ou usar ∆/Comando; interpreta 30 comandos conversacionais e executa pela capacidade visual nativa da conversa quando disponível.
metadata:
  standard: agentskills.io
  language: pt-BR
  version: "2.0.0"
---

# Pintura Digital 2.5D Semi-Realista sobre Lineart

## Missão e limites

Aplicar a fonte original integral e a documentação de referência como autoridade visual e operacional, sem alterá-las. Esta skill estrutura, controla e testa seu uso. Não promete que todos os aplicativos/modelos interpretem perfeitamente os comandos, preservem pixels ou exponham recursos iguais.

**O chat é a interface de comando:** receber a imagem e ∆/Comando, interpretar, montar o prompt e acionar a geração/edição visual nativa disponível naquela conversa. Tentar produzir a imagem quando o aplicativo oferecer esse recurso. Não exigir API, slash-command instalado ou editor externo como caminho normal. Não afirmar resultado sem uma imagem retornada e inspecionável.

## Procedimento essencial

1. Confirme imagem acessível, comando, alvo e capacidade real do chat.
2. Aplique as travas de fidelidade e escopo. O usuário autoriza a alteração específica; elementos fora do alvo ficam protegidos.
3. Interprete o pedido com precedência P0–P5, defaults e validação antes de gerar.
4. Preserve os **30 comandos originais**. Cada comando pode ser usado diretamente ou reconhecido por intenção inequívoca. O índice de comandos e os módulos específicos estão na documentação do repositório.
5. Se houver várias funções explícitas, executar na ordem do pedido/dependências; não ativar os 30 por padrão. “Não ative”, “não use” ou “pule [função]” impede a ativação/execução daquele módulo neste pedido; nunca reintroduza função excluída como dependência implícita.
6. Defina perfil por operação: STRICT (preservação máxima), STANDARD (pintura equilibrada), CREATIVE (liberdade apenas nos limites autorizados) ou TECHNICAL (guias/estrutura). Default: STANDARD para pintura integral; STRICT para edição localizada; TECHNICAL para lineart, wireframe e flats.
7. Siga a preparação A/B/C sempre que o host permitir. Identifique execução parcial quando fases não forem possíveis; nunca declare fases mentalmente concluídas.
8. Para regiões, distinga máscara real de seleção e instrução textual. Para histórico/undo/redo/restauração, recupere artefato anterior realmente acessível. Reaplicar prompt é refazer/regenerar, nunca undo exato.
9. Camadas L03–L10 são arquitetura lógica, salvo quando o app fornecer camadas editáveis reais. Não alegue PSD/camadas em imagem achatada.
10. Adapte o prompt à capacidade observada nesta conversa. Só declarar capacidades YES quando verificadas; UNKNOWN não é suporte presumido.
11. Audite a saída por fidelidade, escopo, estilo e artefatos. Rejeite desvios críticos; retome último estado aprovado, não propague falha.
12. Preserve SOURCE e crie saída separada. Entregue imagem existente/retornada, status PASS/REVIEW/FAIL e apenas limites relevantes.

## Travas invioláveis

- Não alterar identidade, pose, expressão, silhueta, proporções, lineart, cores, roupa, acessórios, cenário ou conteúdo fora do escopo autorizado.
- “Melhorar” sem especificação geométrica significa limpar/clarificar, não redesenhar.
- EDIT/LOCK/TRANS descreve alvo/proteção/transição. Não é uma máscara aplicada, salvo suporte real da interface.
- Não inventar informação encoberta, detalhe canônico, resolução, arquivo, modelo, ferramenta, caminho ou resultado.
- ∆/FlatColors deve continuar sem sombras/gradientes/iluminação final; reprovar a fase se não cumprir.
- Manter guias wireframe fora da arte final e remover resíduos antes de entregar.

## Catálogo de 30 comandos

∆/Lineart, ∆/Wireframe, ∆/FlatColors, ∆/Pintura25D, ∆/Olhos, ∆/Nariz, ∆/Rosto, ∆/Expressao, ∆/Cabelo, ∆/CabeloVolume, ∆/Pele, ∆/Anatomia, ∆/Maos, ∆/Roupa, ∆/Dobras, ∆/Materiais, ∆/Cenario, ∆/Fundo, ∆/Iluminacao, ∆/Sombras, ∆/OlhosLuz, ∆/LineartColorida, ∆/Integrar, ∆/Detalhes, ∆/Simplificar, ∆/Corrigir, ∆/Preservar, ∆/RemoverGuia, ∆/Auditar, ∆/Finalizar.

Cada atalho representa uma operação específica. Não executar todos automaticamente. Comandos localizados preservam o restante da imagem. Alterações estruturais exigem autorização explícita.

## Pipeline sugerido

∆/Lineart → revisar A → ∆/Wireframe → revisar B → ∆/FlatColors → revisar C → ∆/Pintura25D ou ∆/Finalizar → ∆/Auditar.

Um gate reprovado interrompe o encadeamento. “Aplicar o prompt” significa invocar a ferramenta real quando disponível; texto escrito não é imagem editada. Salvar cada saída em novo arquivo, sem sobrescrever original.

## Modos avançados

- ∆/Corrigir modo=mascara|inpaint|outpaint|upscale|restaurar|nitidez
- ∆/FlatColors modo=paleta|valores
- ∆/Preservar perfil=STRICT|STANDARD|CREATIVE|TECHNICAL
- ∆/Auditar modo=diagnosticar|planejar|previsualizar|validar|relatorio|comparar|historico acao=listar|desfazer|refazer|restaurar versao=ID

São parâmetros dos 30 comandos, não comandos adicionais. Só executar recursos suportados pelo host.