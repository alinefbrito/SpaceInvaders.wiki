# Starfield

Constrói o efeito de campo estelar da tela através dos métodos implementados, conforme descritos a seguir
### constructor(ctx)
recebe como parametro o contexto do Canvas
Define os valores iniciais e define o tamanho do elemento canvas para corresponder a janela.

## inicializa()
Define o Event listener que reescalona o canvas quando a janela é redimensionada.
É necessário criar um cópia do contexto :
    var self = this;
para poder efetuar as alterações, uma vez que o mesmo é redefinido quando há modificações na tela

## start()

Define o conjunto inicial de estrelas que compõem o campo estelar, instanciado a classe Star.

Declara uma função de atualização através do set Interval, que irá atualizar as estrelas exibidas na tela

## desenha()

desenha as estrelas definidas no método start na tela

##   update()
Atualiza as estrelas presentes na tela criando a sensação de movimento