import pygame,sys,random, time, glob, os

pygame.init()
pygame.font.init()

myfont = pygame.font.SysFont("Comic Sans MS", 30, True, True)


black = 0, 0, 0
red = 255, 0, 0

screensize = width,height = 720,720

screen = pygame.display.set_mode(screensize)

currentkeys = []
previouskeys = []

multishot = False


textures = {}

playertex = pygame.image.load("ship.png")
alientex = []
alientex.append(pygame.image.load("alien.jpg"))
alientex.append(pygame.image.load("alien1.jpg"))
alientex.append(pygame.image.load("alien2.jpg"))
alientex.append(pygame.image.load("alien3.jpg"))
comettex = pygame.image.load("follow_comet.png")
powerup1 = pygame.image.load("powerup1.png")

pngs = glob.glob(os.getcwd() + "/*.png")
jpgs = glob.glob(os.getcwd() + "/*.jpg")

tempfiles = []

for _ in pngs:
	tempfiles.append(_)

for _ in jpgs:
	tempfiles.append(_)

allfiles = []

for tempfile in tempfiles:
	filename = tempfile.split("/")[-1]
	allfiles.append(filename)
	textures[filename.split(".")[0]] = pygame.image.load(filename)


bullettex = pygame.image.load("bullet.png")

background = pygame.image.load("space.png")
backgroundy = 0
backgroundspeed = 20
comet = pygame.image.load("comet.jpg")

upgrades = 0

def get_texture(key):
	return textures[key]

def sign(x):
	if x > 0:
		return 1
	elif x < 0:
		return -1
	else:
		return 0

def key_pressed(key):
	if currentkeys[key] and not previouskeys[key]:
		return True
	
	return False

def key_pressing(key):
	if currentkeys[key]:
		return True

	return False
	

class GraphObject(pygame.sprite.Sprite):

	def __init__(self, texture, colorkey, pos):
		self.image = texture
		self.image.set_colorkey(colorkey)
		self.pos = pos

	def update(self,canvas):
		canvas.blit(self.image, self.pos)


class PowerUp(GraphObject):
	def __init__(self, texture, pos, onhit, speed):
		self.pos = pos
		self.image = texture
		self.executeonhit = onhit
		self.speed = speed
		self.rect = self.image.get_rect()
		self.update_rect()
		self.dead = False

	def update(self, canvas, player):
		canvas.blit(self.image, self.pos)

		self.pos[1] += self.speed

		if self.rect.colliderect(player.rect):
			self.executeonhit()
			self.dead = True

		self.update_rect()

	def update_rect(self):
		self.rect.x = self.pos[0]
		self.rect.y = self.pos[1]

class Player(GraphObject):

	def __init__(self):
		GraphObject.__init__(self, get_texture("ship"), black, [720 / 2, 720 - 120])
		self.rect = self.image.get_rect()
		self.update_rect()
		self.score = 0
		self.speed = 6
		self.shots = 1

	def update(self, canvas, bullets):
		GraphObject.update(self, canvas)

		if key_pressing(pygame.K_UP):
			if self.pos[1] > 4:
				self.move(0, -self.speed)

		if key_pressing(pygame.K_DOWN):
			if self.pos[1] < 720 - 70:
				self.move(0, self.speed)

		if key_pressing(pygame.K_LEFT):
			if self.pos[0] > 0:
				self.move(-self.speed, 0)

		if key_pressing(pygame.K_RIGHT):
			if self.pos[0] < 720 - 90:
				self.move(self.speed, 0)


		if key_pressed(pygame.K_SPACE):
			bulletpos = [self.pos[0], self.pos[1]]
			bulletpos[0] += 90 / 2
			bulletpos[0] -= 10 / 2
			bulletpos[1] -= 20

			for _ in range(0, self.shots):
				delta = 25

				middle = (delta * (self.shots - 1)) / 2

				startpos = bulletpos[0] - middle
				
				index_ = 0
				for _ in range(0, self.shots):
					temppos = [startpos + (index_ * delta), bulletpos[1]-20]
					bullets.append(Bullet(temppos, -10))
					index_ += 1


		self.update_rect()

	def move(self, x, y):	
		self.pos[0] += x
		self.pos[1] += y

	def update_rect(self):
		self.rect.x = self.pos[0]
		self.rect.y = self.pos[1]



class Alien(GraphObject):

	def __init__(self, pos, speed):
		GraphObject.__init__(self, alientex[random.randint(0, 3)], black, pos)
		self.speed = speed
		self.rect = self.image.get_rect()
		self.update_rect()
		self.dead = False

	def update(self, canvas, bullets, player, aliens):
		GraphObject.update(self, canvas)

		self.pos[1] += self.speed
		self.update_rect()

		for bullet in bullets:
			if self.rect.colliderect(bullet.rect):
				self.dead = True
				bullet.dead = True

				lastscore = player.score
				player.score += self.speed

				if player.score % 50 < lastscore % 50:
					aliens.append(Alien([random.randint(0, 720 - 100), -50], random.randint(3, 7)))
					if random.randint(1, 40) == 2:
						multishot = True
					player.speed += 3

		if self.pos[1] > 720:
			sys.exit()

	def update_rect(self):
		self.rect.x = self.pos[0]
		self.rect.y = self.pos[1]

class Bullet(GraphObject):

	def __init__(self, pos, speed):
		GraphObject.__init__(self, bullettex, black, pos)
		self.speed = speed
		self.rect = self.image.get_rect()
		self.update_rect()
		self.dead = False

	def update(self, canvas, player):
		GraphObject.update(self, canvas)

		self.pos[1] += self.speed
		self.update_rect()

		if self.pos[1] < 1:
			player.score -= 1
			self.dead = True
		
	def update_rect(self):
		self.rect.x = self.pos[0]
		self.rect.y = self.pos[1]

class Follow_comet(GraphObject):

	def __init__(self, pos, speed):
		GraphObject.__init__(self, comettex, black, pos)
		self.speed = speed
		self.rect = self.image.get_rect()
		self.update_rect()
		self.dead = False

	def update(self, canvas, player):
		GraphObject.update(self, canvas)

		self.pos[0] += self.speed
		self.update_rect()

		if self.rect.colliderect(player.rect):
			sys.exit()
			
		
	def update_rect(self):
		self.rect.x = self.pos[0]
		self.rect.y = self.pos[1]

class Comet(GraphObject):

	def __init__(self, pos, speed):
		GraphObject.__init__(self, comet, black, pos)
		self.speed = speed

	def update(self, canvas):
		self.pos[0] += self.speed
		self.pos[1] -= self.speed * 2
		GraphObject.update(self, canvas)

player = Player()

bullets = []
aliens = []
comets = []
follow_comets = []
powerups = []
counter = 0

def myonhit():
	player.shots = 3

aliens.append(Alien([720 / 2, -50], 5))
powerups.append(PowerUp(powerup1, [720 / 2, -100], myonhit, 10))

while 1:
	for event in pygame.event.get():
		if event.type == pygame.QUIT:
			sys.exit()

	screen.fill(black)
	screen.blit(background, [0, backgroundy])
	screen.blit(background, [0, backgroundy - 720])

	backgroundy += backgroundspeed

	if backgroundy > 720:
		backgroundy = 0

	for alien in aliens:
		alien.update(screen, bullets, player, aliens)
		if alien.dead:
			aliens.remove(alien)
			aliens.append(Alien([random.randint(0, 720 - 100), -50], random.randint(3, 7)))

	for bullet in bullets:
		bullet.update(screen, player)
		if bullet.dead:
			bullets.remove(bullet)

	for powerup in powerups:
		powerup.update(screen, player)
		if powerup.dead:
			powerups.remove(powerup)

	for follow_comet in follow_comets:
		follow_comet.update(screen, player)
		if follow_comet.dead:
			follow_comets.remove(follow_comet)

	for comet_ in comets:
		comet_.update(screen)

	counter += 1

	currentkeys = pygame.key.get_pressed()


	if random.randint(1, 180) == 1 or key_pressed(pygame.K_c):
		comets.append(Comet([-320, 720 + 240], 10))

	if key_pressed(pygame.K_f) or counter >= 180:
		number = [-1,1][random.randint(0,1)]
		follow_comets.append(Follow_comet([360 + 680 * number, player.pos[1]], -10 * number))
		counter = 0

	player.update(screen, bullets)

	text = myfont.render(str(player.score) + "\n" + str(len(bullets)), True, red, None)
	screen.blit(text, [20, 20])

	pygame.display.flip()
	backgroundspeed = player.speed

	previouskeys = currentkeys
	time.sleep(1.0/60.0)
