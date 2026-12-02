
import math
import sys
import pygame

CHARS = " .:-=+*#%@"   
FONT_SIZE = 12
COLS = 100               
FPS = 30
GREEN = (0, 255, 70)


class GlyphCache:
 

    def __init__(self, font):
        self.font = font
        self.cache = {}

    def get(self, char, color):
        key = (char, color)
        if key not in self.cache:
            self.cache[key] = self.font.render(char, True, color)
        return self.cache[key]


def quantize(rgb, step=32):

    return tuple(min(255, c // step * step + step // 2) for c in rgb[:3])


def cells_from_image(surface, cols, rows):

    small = pygame.transform.smoothscale(surface, (cols, rows))
    cells = []
    for y in range(rows):
        for x in range(cols):
            r, g, b, _ = small.get_at((x, y))
            lum = (0.299 * r + 0.587 * g + 0.114 * b) / 255
            cells.append((lum, (r, g, b)))
    return cells


def cells_plasma(cols, rows, t):

    cells = []
    cx, cy = cols / 2, rows / 2
    for y in range(rows):
        for x in range(cols):
            v = (
                math.sin(x * 0.15 + t)
                + math.sin(y * 0.30 + t * 1.3)
                + math.sin((x + y * 2) * 0.08 + t * 0.7)
                + math.sin(math.hypot(x - cx, (y - cy) * 2) * 0.2 - t * 2)
            )
            lum = (v + 4) / 8
            color = (
                int(255 * lum),
                int(255 * (1 - lum)),
                int(255 * abs(math.sin(lum * math.pi))),
            )
            cells.append((lum, color))
    return cells


def draw_cells(screen, cells, cols, glyphs, cw, ch, colored):
    last = len(CHARS) - 1
    for i, (lum, rgb) in enumerate(cells):
        char = CHARS[max(0, min(last, int(lum * last)))]
        if char == " ":
            continue
        color = quantize(rgb) if colored else GREEN
        screen.blit(glyphs.get(char, color), ((i % cols) * cw, (i // cols) * ch))


def main():
    pygame.init()
    pygame.display.set_caption("ASCII art")

    font = pygame.font.SysFont("couriernew,consolas,dejavusansmono,monospace", FONT_SIZE)
    cw, ch = font.size("M")          # размер одной ячейки
    glyphs = GlyphCache(font)

    source = None
    if len(sys.argv) > 1:
        try:
            source = pygame.image.load(sys.argv[1])
        except (pygame.error, FileNotFoundError) as e:
            print(f"Не удалось загрузить картинку: {e}")
            sys.exit(1)
        w, h = source.get_size()
        rows = max(1, int(COLS * h / w * cw / ch))
    else:
        rows = int(COLS * 9 / 16 * cw / ch)

    screen = pygame.display.set_mode((COLS * cw, rows * ch))
    clock = pygame.time.Clock()

    static_cells = None
    if source is not None:
        static_cells = cells_from_image(source.convert(), COLS, rows)

    colored = True
    t = 0.0
    running = True
    while running:
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                running = False
            elif event.type == pygame.KEYDOWN:
                if event.key == pygame.K_ESCAPE:
                    running = False
                elif event.key == pygame.K_c:
                    colored = not colored
                elif event.key == pygame.K_s:
                    pygame.image.save(screen, "ascii_screenshot.png")

        cells = static_cells if static_cells is not None else cells_plasma(COLS, rows, t)

        screen.fill((0, 0, 0))
        draw_cells(screen, cells, COLS, glyphs, cw, ch, colored)
        pygame.display.flip()

        t += 0.05
        clock.tick(FPS)

    pygame.quit()


if __name__ == "__main__":
    main()
