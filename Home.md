Welcome to the discussion-renaud wiki!
yo
yo
cv renaud
cv ett mon petit main cypher sucré 
bien bien 

Noah:Yo la team bien ou bien
Gaspard: wsh les BG
Renaud : *bande de panique* ca va merci 
Noah:dose bg il peut voir sur nos ecran 
Renaud: mb mb mais j'ai quand même le droit de mettre des bandages par panique
Noah : envoie le github de salome et philou
Noah: tkt
Noah : RENAUD DEPECHE
phileascrei
NOAH : explique leur comment on envoie un message
greg : ca dit quoi l'equipe
https://deadshot.io/?party=yarxrz
Noah: bien pour moi bg
caca
arretre decrire nimp
c pas le zoo
ya qq encore la ??
Noah oe mettez vos blaze svp
Gaspard: ok
Noah ; au revoir les bg
noah : Yo renaud
clem : zzzzzzzzzzzzz
noah : yo la team
NOAH HELLO EVERYBODY
https://deadshot.io/?party=yarxrz

from utils import*
import pygame

pygame.init()
clock = pygame.time.Clock()
running = True 
game_active = False

poisson = Poisson(0, 0)
hunger = 300
max_hunger = 300

mechants_poissons = []
for _ in range(10):
                x = random.randint(350, 575)
                y = random.randint(240, 305)
                mechant_poisson = PoissonBouffe(x, y)
                print(f"Poisson à ({x}, {y})")
                mechants_poissons.append(mechant_poisson)
font = pygame.font.Font(None, 74)
Death_text = font.render("YOU DIED", True, (255, 0, 0))
Start_text = font.render("PRESS SPACE TO START", True, (255, 0, 0))
bar_width = 200
bar_height = 30
requin = PoissonRequin(300,300)
algue = Algues(500,500)
timer = 0
timer += 1
background = pygame.Surface((25*32, 25*32))


merci nono
