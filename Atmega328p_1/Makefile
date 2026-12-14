MCU = atmega328p
F_CPU = 16000000UL
BAUD = 115200
PORT = COM3
SRC = main.c
TARGET = blink

CC = avr-gcc
OBJCOPY = avr-objcopy
AVRDUDE = avrdude
CFLAGS = -mmcu=$(MCU) -DF_CPU=$(F_CPU) -Os

all: $(TARGET).hex
$(TARGET).elf: $(SRC)
	$(CC) $(CFLAGS) -Os -o $@ $<
$(TARGET).hex: $(TARGET).elf
	$(OBJCOPY) -O ihex $< $@
upload: $(TARGET).hex
	$(AVRDUDE) -D -p $(MCU) -c arduino -P $(PORT) -b $(BAUD) -U flash:w:$<

clean:
	del $(TARGET).elf $(TARGET).hex || exit 0