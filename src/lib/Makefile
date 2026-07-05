AR = ar rcs
CC = gcc

TARGET = libshine.a

SRCS  = bitstream.c
SRCS += huffman.c
SRCS += l3bitstream.c
SRCS += l3loop.c
SRCS += l3mdct.c
SRCS += l3subband.c
SRCS += layer3.c
SRCS += reservoir.c
SRCS += tables.c

INC_DIR = ..

OBJS = $(SRCS:.c=.o)

CFLAGS  = -c
CFLAGS += $(addprefix -I, $(INC_DIR)) -m32

all: $(TARGET)

$(TARGET): $(OBJS)
	$(AR) $@ $^

.o: .c
	$(CC) $(CFLAGS) -o $@ $<

clean:
	rm -f $(OBJS) $(TARGET)

echo:
	echo $(OBJS)

