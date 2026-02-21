CFLAGS = -MMD -MP -Wall

PROGRAMS = programm
OBJECTS = connection.o gate.o type.o
ALLOBJECTS = $(OBJECTS) $(patsubst %,%.o,$(PROGRAMS))

# Detect Windows
ifeq ($(OS),Windows_NT)
	RM = del /Q
	EXE = .exe
else
	RM = rm -f
	EXE =
endif

default: $(PROGRAMS)

programm: $(OBJECTS)
	$(CC) $(OBJECTS) -o $@$(EXE)

clean:
	-$(RM) $(ALLOBJECTS) $(ALLOBJECTS:%.o=%.d) $(PROGRAMS)$(EXE)

-include $(ALLOBJECTS:%.o=%.d)