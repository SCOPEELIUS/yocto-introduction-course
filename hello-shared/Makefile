CROSS_COMPILE ?= aarch64-linux-
CC := $(CROSS_COMPILE)gcc

.PHONY: all clean

all: hello libmessage.so

message.o: message.c message.h
	$(CC) -Wall -fPIC -c message.c -o message.o

libmessage.so: message.o
	$(CC) -shared message.o -o libmessage.so

main.o: main.c message.h
	$(CC) -Wall -c main.c -o main.o

hello: main.o libmessage.so
	$(CC) main.o -L. -lmessage -Wl,-rpath,'$$ORIGIN' -o hello

clean:
	rm -f hello libmessage.so *.o
