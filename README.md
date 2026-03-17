**Colisão de Objetos com Pygame**

Este projeto foi desenvolvido em Python com Pygame para simular o movimento de dois objetos na tela, incluindo colisão entre eles e interação com as bordas da janela.

A proposta é mostrar, de forma simples, como funciona a lógica de movimentação em 2D, detecção de colisão e atualização visual em tempo real.

Sobre o projeto

A aplicação exibe dois elementos se movimentando continuamente dentro da janela.
Durante a execução, eles podem:

bater nas bordas da tela

mudar de direção

colidir entre si

alterar a cor após a colisão

Esse tipo de lógica é bastante usado como base em jogos e simulações gráficas.

Recursos utilizados

No desenvolvimento do projeto foram trabalhados conceitos como:

loop principal da aplicação

captura de eventos

movimentação com velocidade nos eixos X e Y

detecção de colisão com Rect

tratamento dos limites da janela

renderização de texto na tela

controle de FPS

Tecnologias

Python 3

Pygame

Estrutura do projeto
pygame/
├── README.md
├── teste-pygame.py
└── venv311
Como funciona

Cada objeto possui uma posição e uma velocidade definida.
Ao longo da execução, essas posições são atualizadas continuamente.

Quando um objeto encosta em uma das bordas da janela, sua direção é alterada para que ele continue se movendo dentro da área visível.

Quando os dois objetos se encontram, a colisão é detectada e novas velocidades são atribuídas, deixando a movimentação dinâmica. Além disso, a cor dos elementos pode ser modificada, tornando a simulação mais visual.

Execução

Primeiro, instale a biblioteca necessária:

pip install pygame

Depois, execute o arquivo principal:

python teste-pygame.py
Objetivo

O objetivo deste projeto é praticar fundamentos importantes da programação gráfica, especialmente:

movimentação de objetos

colisão entre elementos

interação com limites da tela

atualização contínua da interface

Autor

Andre Luis Mari