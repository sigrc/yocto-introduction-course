CC = $(CROSS_COMPILE)gcc
CFLAGS ?= -Wall -Wextra -O2

.PHONY: all clean

all: hello libmessage.so

message.o: message.c message.h
	$(CC) $(CFLAGS) -fPIC -c -o $@ $<

main.o: main.c message.h
	$(CC) $(CFLAGS) -c -o $@ $<

libmessage.so: message.o
	$(CC) -shared -o $@ $^

hello: main.o libmessage.so
	$(CC) -o $@ main.o -L. -lmessage -Wl,-rpath,'$$ORIGIN'

clean:
	rm -f hello libmessage.so *.o