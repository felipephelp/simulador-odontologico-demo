# Simulador odontológico 3D

Simulador de treino em cirurgia odontológica. O aluno conhece o caso, opera em uma sala 3D e recebe uma avaliação do próprio desempenho.

![Tela inicial do simulador, com os módulos à esquerda e a sala de cirurgia em 3D à direita](imagens/menu.jpg)

Este repositório apresenta o projeto. O código-fonte é privado.

## O que ele faz

- **Um caso completo:** extração do dente 36, da entrevista às orientações finais, em 18 etapas.
- **Quatro módulos de treino:** preparo, anestesia, extração e finalização.
- **Simulação assistida:** o tutor mostra o próximo passo, corrige na hora e barra erros críticos.
- **Simulação independente:** sem dicas nem correção, com avaliação só no final. Pode incluir imprevistos, no nível de residência.
- **Dois controles:** teclado do computador ou celular.
- **Avaliação em três papéis:** o analisador mede, o criticador contesta e o juiz decide se o procedimento foi válido. São regras fixas, então o mesmo desempenho recebe sempre a mesma nota.
- **Estudo depois do procedimento:** o relatório mostra o que rever e por quê.

![Primeira etapa do caso: conferir a ficha do paciente fictício](imagens/procedimento.jpg)

## Como foi feito

| Parte | Tecnologia |
| --- | --- |
| Cena 3D | Three.js, com geometria procedural e texturas PBR geradas por código |
| Programa para Windows | Go |
| Banco de dados local | SQLite |
| Fila de espera para uso simultâneo | Go |

## Situação

Em desenvolvimento. O conteúdo clínico ainda não foi revisado por um cirurgião-dentista e não deve ser usado em ensino. O paciente é fictício.

## Direitos

Todos os direitos reservados. As imagens e os textos podem ser vistos aqui, mas não reutilizados sem autorização.
