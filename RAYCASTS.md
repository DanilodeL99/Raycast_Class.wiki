# Raycasts

O projeto utiliza três tipos de raycast, cada um com uma função diferente.

## Raycast Tipo 1
Esse raycast é ativado com o botão esquerdo do mouse.

- Sai da câmera do jogador.
- Verifica se há um alvo na direção da mira.
- Quando encontra um alvo, ele é destruído.
- A pontuação aumenta quando o acerto acontece.

## Raycast Tipo 2
Esse raycast é o SphereCast, ativado com o botão direito do mouse.

- Sai da câmera do jogador.
- Ao colidir com algo, procura objetos próximos dentro de uma área.
- Os alvos próximos ficam vermelhos.

## Raycast Tipo 3
Esse raycast é o RaycastAll, ativado pela tecla K.

- Varre a direção da câmera.
- Detecta todos os alvos atingidos.
- Cria cubos azuis nos pontos da colisão.

## Descrição
Os três raycasts foram usados para cumprir o requisito da atividade e também para deixar a cena mais interessante. Cada um deles executa uma ação diferente, o que torna a jogabilidade variada e demonstra de forma prática o funcionamento dos raios na Unity.
