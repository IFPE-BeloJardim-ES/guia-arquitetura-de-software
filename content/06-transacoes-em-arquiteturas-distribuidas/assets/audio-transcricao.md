# Transcrição do Áudio — Transações Distribuídas: 2PC e Saga

Esta é a transcrição do episódio de áudio gerado pelo NotebookLM a partir do texto e das referências do tópico Transações Distribuídas: 2PC e Saga.

Bom, imagina que um grupo de amigos decide comprar ingressos para um show super concorrido.
A regra é clara.
Tipo, ou todo mundo garante um lugar e confirma a van, ou a compra inteira cai.
É o famoso ou tudo ou nada, pra ninguém acabar ficando de fora.
Exato.
Parece simples na teoria.
Mas no mundo da tecnologia de hoje, garantir esse ou tudo ou nada virou um verdadeiro desafio.
Certo, vamos destrinchar isso nessa nossa imersão de hoje.
Porque na época das aplicações monolíticas antigas, a vida era mansa.
O banco de dados era um só.
Sim, dava um erro no meio do caminho e um simples comando de rollback desfazia tudo.
Era bem tranquilo.
Pois é, mas o problema é que a gente fatiou os sistemas.
E fatiamos muito.
Tipo, demais mesmo.
Na arquitetura moderna de microsserviços, o serviço de estoque guarda os produtos em um canto.
Aí o de pagamento processa o cartão no outro e o de frete já vive num terceiro servidor.
Cada um com seu próprio banco de dados totalmente independente.
Exatamente.
O desafio agora é manter a consistência entre peças que nem se conhecem direito, sabe?
Se o pagamento passa, mas o frete cai bem na mesma hora, não existe mais aquele botão mágico global pra cancelar tudo.
Nossa, e se a gente perdeu esse botão mágico, como é que se impede de cobrar por um produto que já esgotou no estoque?
Bom, o que é fascinante aqui é que existem duas grandes abordagens no mercado pra tentar resolver isso.
A primeira é o protocolo 2PC, o Two-Phase Commit.
Que a gente pode pensar como um general rigoroso, certo?
Perfeito.
É bem isso.
Ele age como um general, segurando o mundo todo.
Ele manda o exército inteiro parar o que tá fazendo, segurar as posições e só avançar quando absolutamente todos gritarem ok.
É, soa bem seguro.
Mas parando pra pensar, manter o ambiente inteiro travado, só esperando uma resposta de cada pequena peça, isso não acaba criando um gargalo absurdo no sistema?
Ah, criou um gargalo monumental.
O grande problema do 2PC é justamente o custo gigante dessa trava.
Como assim na prática?
Tipo, na primeira fase, a de preparação, o coordenador pergunta se todos os serviços podem fazer a alteração.
Aí ele simplesmente bloqueia os recursos.
Tudo congela.
Só na segunda fase a execução acontece de fato.
E isso derruba o desempenho.
Muito.
O texto traz um dado bem alarmante.
Sob uma alta disputa, tipo umas 500 threads simultâneas, a taxa de sucesso do 2PC desaba pra uns míseros 3%.
3%?
Sim.
Gente, isso é muito pouco.
Sim.
O sistema processa só 12,7 transações por segundo.
Espera, apenas 12 por segundo?
Aqui a coisa fica incrivelmente interessante.
Porque isso não sustenta nenhum aplicativo de delivery numa noite de sexta-feira.
É, nem pensar, cai tudo.
Se travar tudo custa tão caro assim, a saída seria simplesmente parar de tentar sincronizar o sistema inteiro de uma vez só.
E é exatamente aí que a arquitetura saga ganha espaço.
Diferente do general rigoroso, a saga funciona mais como uma bailarina flexível.
Oh, gostei da analogia.
Ela desiste da ideia de travar o mundo, né?
Isso.
Em vez de uma transação gigante e síncrona, a saga usa uma sequência de transações locais menores, sabe?
Bem independentes.
Entendi.
Então cada serviço faz a sua parte super rápido, salva e já libera a trava para o próximo cliente.
Mas, peraí.
Pode falar.
Na arquitetura saga, se cada serviço faz o seu pedaço independente e a gente precisa usar ações de compensação para desfazer as coisas de trás para frente quando dá erro, o que acontece se o sistema esquecer de compensar uma falha na transportadora, por exemplo?
Bom, aí entra o perigo da coreografia mal executada.
Imagine um cenário de lentidão com umas 60 falhas de frete, onde o sistema simplesmente falha em executar essa compensação.
Ou seja, ele não avisa os outros serviços para desfazerem a compra.
Exatamente.
O resultado prático, segundo a simulação do texto, é que 60 pares de tênis ficam eternamente bloqueados no estoque e R$ 6 mil são cobrados indevidamente dos clientes.
Credo.
É o que chamam de pedidos zumbis, né?
Isso mesmo.
Se conectarmos isso ao panorama geral, é o grande trade-off dessa história toda.
O 2PC cobra em desempenho e disponibilidade para dar aquela consistência imediata.
Já a saga entrega a rapidez extrema que a gente quer hoje em dia, mas obriga a engenharia a lidar com o caos de estados temporariamente inconsistentes.
Sim, é o equilíbrio constante.
A saga aceita uns segundos de inconsistência, de propósito, só para garantir que milhares de pedidos fluam sem travar nada.
Então, o que tudo isso significa na prática para quem acompanha a gente?
Fica claro que cada compra rápida online, tipo num dia de alto tráfego, depende inteiramente dessa dança invisível de compensações.
É uma engenharia brilhante por trás das compras de todo dia.
Mas isso deixa um ponto final para a gente pensar.
A saga aceita esses segundos de inconsistência para garantir velocidade no varejo, certo?
Certo.
Mas como será que os sistemas financeiros de altíssimo risco lidam com isso?
Tipo bolsas de valores fechadas.
Sabendo que uma fração de segundo de dados intermediários inconsistentes ali pode custar milhões de dólares, até que ponto a bailarina consegue dançar livremente antes de precisarmos chamar o general de volta?
