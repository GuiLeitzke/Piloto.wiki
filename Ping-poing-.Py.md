import turtle

# Configuração da tela
tela = turtle.Screen()
tela.title("Jogo Pong")
tela.bgcolor("black")
tela.setup(width=800, height=600)
tela.tracer(0)  # Desliga a animação automática para otimizar o controle manual

# Raquete da esquerda
raquete_esquerda = turtle.Turtle()
raquete_esquerda.speed(0)
raquete_esquerda.shape("square")
raquete_esquerda.color("white")
raquete_esquerda.shapesize(stretch_wid=6, stretch_len=1)  # Raquete mais alta
raquete_esquerda.penup()
raquete_esquerda.goto(-350, 0)

# Raquete da direita
raquete_direita = turtle.Turtle()
raquete_direita.speed(0)
raquete_direita.shape("square")
raquete_direita.color("white")
raquete_direita.shapesize(stretch_wid=6, stretch_len=1)
raquete_direita.penup()
raquete_direita.goto(350, 0)

# Bola
bola = turtle.Turtle()
bola.speed(1)
bola.shape("square")
bola.color("white")
bola.penup()
bola.goto(0, 0)
bola.dx = 0.175
bola.dy = -0.175

# Função para mover a raquete esquerda para cima
def raquete_esquerda_cima():
    y = raquete_esquerda.ycor()
    if y < 250:
        y += 20
    raquete_esquerda.sety(y)

# Função para mover a raquete esquerda para baixo
def raquete_esquerda_baixo():
    y = raquete_esquerda.ycor()
    if y > -240:
        y -= 20
    raquete_esquerda.sety(y)

# Função para mover a raquete direita para cima
def raquete_direita_cima():
    y = raquete_direita.ycor()
    if y < 250:
        y += 20
    raquete_direita.sety(y)

# Função para mover a raquete direita para baixo
def raquete_direita_baixo():
    y = raquete_direita.ycor()
    if y > -240:
        y -= 20
    raquete_direita.sety(y)

# Teclas de controle
tela.listen()
tela.onkey(raquete_esquerda_cima, "w")
tela.onkey(raquete_esquerda_baixo, "s")
tela.onkey(raquete_direita_cima, "Up")
tela.onkey(raquete_direita_baixo, "Down")

# Loop principal do jogo
while True:
    tela.update()  # Atualiza a tela manualmente para otimizar a animação
    
    # Move a bola
    bola.setx(bola.xcor() + bola.dx)
    bola.sety(bola.ycor() + bola.dy)
    
    # Colisão com a borda superior
    if bola.ycor() > 290:
        bola.sety(290)
        bola.dy *= -1
    
    # Colisão com a borda inferior
    if bola.ycor() < -290:
        bola.sety(-290)
        bola.dy *= -1
    
    # Colisão com a raquete esquerda
    if bola.xcor() > -340 and bola.xcor() < -330 and (bola.ycor() < raquete_esquerda.ycor() + 50 and bola.ycor() > raquete_esquerda.ycor() - 50):
        bola.setx(-330)
        bola.dx *= -1
    
    # Colisão com a raquete direita
    if bola.xcor() < 340 and bola.xcor() > 330 and (bola.ycor() < raquete_direita.ycor() + 50 and bola.ycor() > raquete_direita.ycor() - 50):
        bola.setx(330)
        bola.dx *= -1
    
    # Se a bola passar de um lado, reinicia no centro
    if bola.xcor() > 390:
        bola.goto(0, 0)
        bola.dx *= -1

    if bola.xcor() < -390:
        bola.goto(0, 0)
        bola.dx *= -1
