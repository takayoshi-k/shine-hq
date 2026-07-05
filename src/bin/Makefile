AR = ar rcs
CC = gcc

TARGET = mp3enc

LIBDIR = ../lib
LIBTARGET = $(LIBDIR)/libshine.a

SRCS  = main.c wave.c

INC_DIR = . $(LIBDIR)

OBJS = $(SRCS:.c=.o)

CFLAGS  = -c
CFLAGS += $(addprefix -I, $(INC_DIR)) -m32
LDFLAGS = $(addprefix -L, $(INC_DIR)) -m32 -lshine -lm

all: $(TARGET)

$(TARGET): $(LIBTARGET) $(OBJS)
	$(CC) -o $@ $^ $(LDFLAGS)

$(LIBTARGET):
	$(MAKE) -C $(LIBDIR)

.o: .c
	$(CC) $(CFLAGS) -o $@ $<

clean:
	rm -f $(OBJS) $(TARGET)

cleanall: clean
	$(MAKE) -C $(LIBDIR) clean

run:
	./$(TARGET) /home/taka/Contents/Music/zard/zard01.wav $(OUTF)
