CXX = g++
CXXFLAGS = -MMD -MP -Wall

PROGRAMS = programm
OBJECTS = connection.o gate.o type.o programm.o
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
	$(CXX) $(OBJECTS) -o $@$(EXE) -mconsole

clean:
	-$(RM) $(ALLOBJECTS) $(ALLOBJECTS:%.o=%.d) $(PROGRAMS)$(EXE) 2>NUL

-include $(ALLOBJECTS:%.o=%.d)