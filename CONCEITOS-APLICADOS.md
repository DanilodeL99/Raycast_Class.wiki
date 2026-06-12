# Desenvolvimento e conceitos aplicados

Durante o desenvolvimento, foram aplicados vários conceitos de programação e Unity.

## 1. Prefabs
O alvo foi transformado em prefab para permitir sua instância por código.

## 2. Instanciação por código
O sistema de spawn usa Instantiate() para criar novos alvos automaticamente.

## 3. Raycast
O Physics.Raycast() foi usado para detectar objetos diretamente na direção da câmera.

## 4. SphereCast
O Physics.SphereCast() foi usado para simular um disparo com área de impacto.

## 5. RaycastAll
O Physics.RaycastAll() foi usado para detectar múltiplas colisões na mesma direção.

## 6. GameObject primitivo via código
Foi criado um cubo com GameObject.CreatePrimitive(PrimitiveType.Cube) para marcar os pontos detectados pelo scanner.

## 7. UI com TextMeshPro
A interface usa textos para pontuação e tempo, além da mira central.

## 8. Controle de tempo
O cronômetro controla o fim da partida e impede o spawn de novos alvos quando o tempo acaba.

## 9. Organização do projeto
O projeto foi separado em scripts, prefabs, materiais e cena.

## Descrição
Esses conceitos foram usados para construir uma cena funcional e coerente, mostrando na prática o uso de raycasts, prefabs, criação de objetos por código e elementos de interface.
