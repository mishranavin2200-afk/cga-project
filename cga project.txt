import pygame
import math
import random

# Initialize pygame
pygame.init()

# Screen settings
WIDTH, HEIGHT = 1000, 600
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Archery Game")

clock = pygame.time.Clock()

# Load Images
background = pygame.image.load(r"C:\Users\idfcadmin\Downloads\background.jpg")
background = pygame.transform.scale(background, (WIDTH, HEIGHT))

archer = pygame.image.load(r"C:\Users\idfcadmin\Downloads\archer.png")
archer = pygame.transform.scale(archer, (200, 200))

target_img = pygame.image.load(r"C:\Users\idfcadmin\Downloads\Target.png")
target_img = pygame.transform.scale(target_img, (100, 100))

# Colors
WHITE = (255,255,255)
BLACK = (0,0,0)
RED = (255,0,0)

# Font
font = pygame.font.SysFont("arial", 32)

# Arrow start position
arrow_start_x = 180
arrow_start_y = HEIGHT - 180

arrow_x = arrow_start_x
arrow_y = arrow_start_y

# Physics (FIXED)
gravity = 0.25
arrow_speed = 28
fired = False

vx = 0
vy = 0

# Target (FIXED closer position)
target_x = random.randint(500, 800)
target_y = random.randint(150, 350)

# Score system
score = 0
arrows_left = 20


# Draw arrow
def draw_arrow(x, y, angle):

    length = 60

    end_x = x + length * math.cos(angle)
    end_y = y - length * math.sin(angle)

    pygame.draw.line(screen, BLACK, (x, y), (end_x, end_y), 5)

    pygame.draw.polygon(screen, BLACK, [
        (end_x, end_y),
        (end_x - 12, end_y - 6),
        (end_x - 12, end_y + 6)
    ])


# Reset arrow
def reset_arrow():
    global arrow_x, arrow_y, fired, vx, vy

    arrow_x = arrow_start_x
    arrow_y = arrow_start_y

    vx = 0
    vy = 0

    fired = False


# Respawn target
def respawn_target():
    global target_x, target_y

    target_x = random.randint(500, 800)
    target_y = random.randint(150, 350)


# Game loop
running = True

while running:

    screen.blit(background, (0,0))

    # Draw archer
    screen.blit(archer, (50, HEIGHT-250))

    # Draw target
    screen.blit(target_img, (target_x-50, target_y-50))

    # Mouse aiming
    mx, my = pygame.mouse.get_pos()

    dx = mx - arrow_x
    dy = arrow_y - my

    aim_angle = math.atan2(dy, dx)

    # Events
    for event in pygame.event.get():

        if event.type == pygame.QUIT:
            running = False

        # Shoot arrow
        if event.type == pygame.MOUSEBUTTONDOWN and not fired and arrows_left > 0:

            fired = True
            arrows_left -= 1

            vx = arrow_speed * math.cos(aim_angle)
            vy = -arrow_speed * math.sin(aim_angle)

        # Restart game
        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_r:

                score = 0
                arrows_left = 10

                respawn_target()
                reset_arrow()

    # Arrow physics
    if fired:

        arrow_x += vx
        arrow_y += vy

        vy += gravity

        # Rotate arrow based on velocity
        arrow_angle = math.atan2(-vy, vx)

        # Collision detection (FIXED)
        dist = math.hypot(arrow_x - target_x, arrow_y - target_y)

        if dist < 40:

            score += 20

            respawn_target()
            reset_arrow()

        # Miss detection
        elif arrow_x > WIDTH or arrow_y > HEIGHT or arrow_y < 0:

            reset_arrow()

    else:
        arrow_angle = aim_angle


    # Draw arrow
    draw_arrow(arrow_x, arrow_y, arrow_angle)

    # UI
    score_text = font.render(f"Score: {score}", True, BLACK)
    arrows_text = font.render(f"Arrows Left: {arrows_left}", True, BLACK)

    screen.blit(score_text, (20,20))
    screen.blit(arrows_text, (250,20))

    # Game Over
    if arrows_left == 0 and not fired:

        gameover = font.render("GAME OVER - Press R to Restart", True, RED)
        screen.blit(gameover, (WIDTH//2 - 220, HEIGHT//2))


    pygame.display.update()
    clock.tick(60)


pygame.quit()
