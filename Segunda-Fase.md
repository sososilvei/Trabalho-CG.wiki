### Objetivo
A segunda fase consiste na **visualização de dois objetos** diferentes, construção das **matrizes na CPU** para envio à GPU, a transformação do **modelo** (uma matriz diferente para cada modelo) e a transformação de **visualização** (uma matriz para toda a cena).

### Implementação
Além do objeto apresentado na fase anterior, uma Espaçonave, foi adicionado um novo objeto, um Astronauta. Foi criado o **Vertex Shader** para aplicar uma **rotação**, uma **translação** e uma redimenção da **escala** da Espaçonave. Já o **Fragment Shader** foi utilizado para adicionar a **cor** azul ao objeto. Foi utilizado o **Vertex Shader** para **transladar**, **rotacionar** e mudar a **escala** do Astronauta, enquanto que o **Fragment Shader** foi utilizado para modificar a **cor** do Astronauta, tornando-o verde. São apresentadas, no código, as **matrizes de transformação**, podendo ser verificadas as tranformações aplicadas a cada objeto.

Para a **Espaçonave** é possível observar uma escala de `25 unidades` em `todos os eixos`, **aumentando** o objeto; uma translação de `-1 unidade` no `eixo z`, fazendo com que o objeto vá para trás, **afastando-o**; uma rotação de `15 graus` no `eixo z`, fazendo com que ela fique **inclinada** como se realmente estivesse voando no espaço.

Já com relação ao **Astronauta**, temos que a escala aplicada foi de `12.6 unidades` em `todos os eixos`, também **aumentando** as dimensões do objeto; uma translação de `-52 unidades` no `eixo x`, fazendo com que o objeto vá para a **esquerda**, separando-o da Espaçonave; uma translação de `-5 unidades` no `eixo z`, fazendo com que o objeto vá para trás, **afastando-o**; uma rotação de `-0.3 graus` no `eixo y`, **girando-o** levemente para o lado direito; uma rotação de `0.3 graus` no `eixo z`, **inclinando-o** levemente para a diagonal esquerda.

### Resultado
![Fase2](https://scontent-gru2-1.xx.fbcdn.net/v/t1.15752-0/p280x280/32149800_1615839558530158_2945844018795249664_n.png?_nc_cat=0&oh=c523c2a6273c9c461204bac28f2a5aeb&oe=5B585E4E)