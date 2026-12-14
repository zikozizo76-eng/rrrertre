import math
import random
import tkinter as tk

PHRASES = [
    "I love you",
    "أحبك",
    "Je t'aime",
    "Te amo",
    "Ti amo",
    "Ich liebe dich",
    "愛してる",
    "사랑해",
    "Eu te amo",
    "Я тебя люблю",
    "Seni seviyorum",
    "Σ' αγαπώ",
    "Kocham cię",
    "Ik hou van jou",
    "Miluji tě",
    "Szeretlek",
    "Jag älskar dig",
    "Jeg elsker deg",
    "Rakastan sinua",
    "Aš tave myliu",
    "Es tevi mīlu",
    "Te iubesc",
    "Обичам те",
    "Volim te",
    "Ljubim te",
    "Aloha au iā 'oe",
    "Ngiyakuthanda",
    "Ndinokuda",
    "Ina son ki",
    "Akeyi",
    "Mina tanda wena",
    "Ti tengu caru",
    "Main tumse pyaar karta hoon",
    "میں تم سے پیار کرتا ہوں",
    "நான் உன்னை காதலிக்கிறேன்",
    "నేను నిన్ను ప్రేమిస్తున్నాను",
    "मैं तुमसे प्यार करता हूँ",
    "Anh yêu em",
    "Tôi yêu bạn",
    "Aku cinta kamu",
    "Saya cinta awak",
    "Mahal kita",
    "ฉันรักคุณ",
    "ខ្ញុំស្រឡាញ់អ្នក",
    "ຂ້ອຍຮັກເຈົ້າ",
    "မင်းကိုချစ်တယ်",
    "মি তোমাক ভাল পাওঁ",
    "আমি তোমাকে ভালোবাসি",
    "હું તને પ્રેમ કરું છું",
    "ನಾನು ನಿನ್ನನ್ನು ಪ್ರೀತಿಸುತ್ತೇನೆ",
    "ഞാൻ നിന്നെ സ്നേഹിക്കുന്നു",
    "මම ඔයාට ආදරෙයි",
    "ང་ཁྱོད་ལ་དགའ་པོ་ཡོད།",
    "ངས་ཁྱོད་ལ་དགའ་པོ་ཡོད",
    "Koro no ka",
    "Mōhio ahau ki a koe",
    "Aroha ahau ki a koe",
    "Ke a o rata",
    "Ke a rata",
    "Ndiyakuthanda",
    "Ndiyabulela",
    "Wo ai ni",
    "我爱你",
    "我愛你",
    "T'estimo",
    "Maite zaitut",
    "Te quero",
    "Bíonn grá agam ort",
    "Tha gaol agam ort",
    "Rwy'n dy garu di",
    "Ek is lief vir jou",
    "Nakupenda",
    "Ninakupenda",
    "Me do",
    "Amore",
]

COLORS = [
    "#ff2a55",
    "#ff4d6d",
    "#ff758f",
    "#ff5c38",
    "#ff85a1",
    "#e63946",
    "#ff6b6b",
    "#ff9ebb",
]

WIDTH, HEIGHT = 900, 750
CENTER_X, CENTER_Y = WIDTH // 2, HEIGHT // 2 - 20


def heart_point(t: float, scale: float = 18.0):
  # معادلة القلب الكلاسيكية
  x = 16 * (math.sin(t) ** 3)
  y = -(
      13 * math.cos(t)
      - 5 * math.cos(2 * t)
      - 2 * math.cos(3 * t)
      - math.cos(4 * t)
  )
  return CENTER_X + x * scale, CENTER_Y + y * scale


def generate_heart_slots(count: int):
  slots = []
  # توزيع النقاط داخل حدود القلب وبمحيطه
  for i in range(count):
    t = random.uniform(0, 2 * math.pi)
    # عامل بين 0.25 و 1.0 لملء القلب وتحديد حوافه
    r = random.uniform(0.25, 1.0) ** 0.55
    hx, hy = heart_point(t, scale=18.5)
    px = CENTER_X + (hx - CENTER_X) * r
    py = CENTER_Y + (hy - CENTER_Y) * r
    slots.append((px, py))
  return slots


class HeartWordsApp:

  def __init__(self, root: tk.Tk):
    self.root = root
    self.root.title("Love in Many Languages — Heart")
    self.canvas = tk.Canvas(
        root, width=WIDTH, height=HEIGHT, bg="#0a0a0f", highlightthickness=0
    )
    self.canvas.pack()

    self.slots = generate_heart_slots(len(PHRASES))
    random.shuffle(self.slots)
    self.index = 0
    self.spawn_next()

  def spawn_next(self):
    if self.index >= len(PHRASES):
      return
    phrase = PHRASES[self.index]
    x, y = self.slots[self.index]
    color = random.choice(COLORS)
    font_size = random.randint(11, 16)

    self.canvas.create_text(
        x,
        y,
        text=phrase,
        fill=color,
        font=("Arial", font_size, "bold"),
    )
    self.index += 1
    # سرعة ظهور العبارات (بالميلي ثانية)
    self.root.after(140, self.spawn_next)


if __name__ == "__main__":
  root = tk.Tk()
  app = HeartWordsApp(root)
  root.mainloop()