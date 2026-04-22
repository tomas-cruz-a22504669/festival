# festival

Descreva aqui as alterações/correções que fez

# Correções do Quiz NOS Alive

### Adição da Rota de Dias
No ficheiro `urls.py`, acrescentei a rota que faltava para a página dos dias.

### Importação de Modelos
No topo do `views.py`, adicionei a importação dos modelos `Palco`, `Dia` e `Concerto`.

### Criação da View de Palcos
No `views.py`, criei a função `palcos_view` (que não existia) para ler os palcos da base de dados.

### Correção da Query do Concerto
Na `concerto_view`, completei a linha de código que vai buscar o concerto específico através do ID.

### Correção da Página de Palcos
No ficheiro `palcos.html`, arranjei o link que estava vazio (`href`) para apontar para o concerto e corrigi a tag que mostra o nome do palco.

### Criação da Página de Dias
Como não existia, criei o ficheiro `dias.html` de raiz com um loop para listar as datas e os respetivos concertos. 