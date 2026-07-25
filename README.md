# sladoled-label-generator
Generator tablic za sladolede
# ==========================================================
# SLADOLED LABEL GENERATOR
# DEL 1
# ==========================================================

!pip -q install pillow reportlab

import os
import math

from PIL import Image
from PIL import ImageDraw
from PIL import ImageFont

from reportlab.pdfgen import canvas
from reportlab.lib.units import mm

# ----------------------------------------------------------
# NASTAVITVE
# ----------------------------------------------------------

DPI = 300

WIDTH_MM = 100
HEIGHT_MM = 80

WIDTH = int(WIDTH_MM / 25.4 * DPI)
HEIGHT = int(HEIGHT_MM / 25.4 * DPI)

BACKGROUND = (247,244,236)

BLACK = (0,0,0)

OUTPUT = "output"
IMAGES = "images"

os.makedirs(OUTPUT, exist_ok=True)
os.makedirs(IMAGES, exist_ok=True)

# ----------------------------------------------------------
# PISAVA
# ----------------------------------------------------------

try:
    TITLE_FONT = ImageFont.truetype("DejaVuSans-Bold.ttf",70)
    TEXT_FONT = ImageFont.truetype("DejaVuSans-Bold.ttf",34)
except:
    TITLE_FONT = ImageFont.load_default()
    TEXT_FONT = ImageFont.load_default()

# ----------------------------------------------------------
# PODATKI
# ----------------------------------------------------------

FLAVORS = [

("LIMONA","limona.png","1,3,6,7,8"),
("LIMETA","limeta.png","1,3,6,7,8"),
("VANILIJA","vanilija.png","3,6,7"),
("MALINA","malina.png","3,6,7,8"),
("BOROVNICA","borovnica.png","3,6,7,8"),
("BANANA","banana.png","3,6,7,8"),
("MANGO","mango.png","3,12"),
("PASIJONKA","pasijonka.png","3,12"),
("MANDARINA","mandarina.png","3,6,7,8"),
("ANANAS","ananas.png","3,6,7,8"),
("JAGODA","jagoda.png","3,6,7,8"),
("BRESKEV","breskev.png","3,6,7,8"),
("LUBENICA","lubenica.png","3,6,7,8"),
("RDEČA GRENIVKA","grenivka.png","3,6,7,8"),
("TEMNA ČOKOLADA Z MALINO","temna_cokolada_malina.png","3,6,7,8")

]

print("Projekt inicializiran.")
print("Velikost:",WIDTH,"x",HEIGHT)
print("Število okusov:",len(FLAVORS))# ==========================================================
# DEL 2 - GENERATOR TABLIC
# ==========================================================

from PIL import ImageOps

def create_label(name, image_file, allergens):

    img = Image.new("RGB", (WIDTH, HEIGHT), (255,255,255))
    draw = ImageDraw.Draw(img)

    # krem ozadje
    draw.ellipse(
        (10,10,WIDTH-10,HEIGHT-10),
        fill=BACKGROUND,
        outline=BLACK,
        width=5
    )

    # notranji rob
    draw.ellipse(
        (25,25,WIDTH-25,HEIGHT-25),
        outline=BLACK,
        width=2
    )

    # naslov
    bbox = draw.textbbox((0,0), name, font=TITLE_FONT)
    tw = bbox[2]-bbox[0]

    draw.text(
        ((WIDTH-tw)/2,55),
        name,
        fill=BLACK,
        font=TITLE_FONT
    )

    # zgornja črta
    draw.line(
        (120,140,WIDTH-120,140),
        fill=BLACK,
        width=2
    )

    # fotografija
    path=os.path.join(IMAGES,image_file)

    if os.path.exists(path):

        fruit=Image.open(path).convert("RGBA")

        fruit.thumbnail((520,360))

        x=(WIDTH-fruit.width)//2
        y=210

        img.paste(fruit,(x,y),fruit)

    else:

        draw.rectangle(
            (330,220,850,560),
            outline=(180,180,180),
            width=2
        )

        draw.text(
            (430,380),
            "MANJKA SLIKA",
            fill=(150,150,150),
            font=TEXT_FONT
        )

    # spodnja črta
    draw.line(
        (120,660,WIDTH-120,660),
        fill=BLACK,
        width=2
    )

    # alergeni
    bbox=draw.textbbox((0,0),"ALERGENI:",font=TEXT_FONT)
    tw=bbox[2]-bbox[0]

    draw.text(
        ((WIDTH-tw)/2,690),
        "ALERGENI:",
        fill=BLACK,
        font=TEXT_FONT
    )

    bbox=draw.textbbox((0,0),allergens,font=TEXT_FONT)
    tw=bbox[2]-bbox[0]

    draw.text(
        ((WIDTH-tw)/2,740),
        allergens,
        fill=BLACK,
        font=TEXT_FONT
    )

    out=os.path.join(OUTPUT,name+".png")

    img.save(out)

    print("✓",out)



for flavor in FLAVORS:

    create_label(
        flavor[0],
        flavor[1],
        flavor[2]
    )

print("")
print("VSE TABLICE SO IZDELANE.")
print("Shranjene so v mapi OUTPUT.")
