CC=gcc
# Le code ne suit pas C23, la norme par défaut des GCC récents
CFLAGS=-std=gnu17

all: Aleatorium

creationmap.o: creationmap.c Aleatorium.h
	$(CC) $(CFLAGS) -c $< -o $@

deplacement.o: deplacement.c Aleatorium.h
	$(CC) $(CFLAGS) -c $< -o $@

detecterdeplacement.o: detecterdeplacement.c Aleatorium.h
	$(CC) $(CFLAGS) -c $< -o $@

intro.o: intro.c Aleatorium.h
	$(CC) $(CFLAGS) -c $< -o $@

Jeu.o: Jeu.c Aleatorium.h
	$(CC) $(CFLAGS) -c $< -o $@

main.o: main.c Aleatorium.h
	$(CC) $(CFLAGS) -c $< -o $@

menu.o: menu.c Aleatorium.h
	$(CC) $(CFLAGS) -c $< -o $@
batum.o : batum.c Aleatorium.h
	$(CC) $(CFLAGS) -c $< -o $@

boss.o : boss.c Aleatorium.h
	$(CC) $(CFLAGS) -c $< -o $@
minijeux.o: minijeux.c Aleatorium.h
	$(CC) $(CFLAGS) -c $< -o $@

outils.o: outils.c Aleatorium.h
	$(CC) $(CFLAGS) -c $< -o $@

param.o: param.c Aleatorium.h
	$(CC) $(CFLAGS) -c $< -o $@

pomme.o : pomme.c Aleatorium.h
	$(CC) $(CFLAGS) -c $< -o $@

qpg.o: qpg.c Aleatorium.h
	$(CC) $(CFLAGS) -c $< -o $@

rapidos.o : rapidos.c Aleatorium.h
	$(CC) $(CFLAGS) -c $< -o $@

sauvegarde.o : sauvegarde.c Aleatorium.h
	$(CC) $(CFLAGS) -c $< -o $@

trouvelemouton.o : trouvelemouton.c Aleatorium.h
	$(CC) $(CFLAGS) -c $< -o $@


Aleatorium: main.o Jeu.o creationmap.o deplacement.o detecterdeplacement.o intro.o \
            menu.o minijeux.o outils.o param.o pomme.o qpg.o rapidos.o sauvegarde.o \
            trouvelemouton.o boss.o batum.o
	$(CC) $^ -o $@ -lncurses

.PHONY: all effacer

effacer:
	rm -f main.o Jeu.o creationmap.o deplacement.o detecterdeplacement.o intro.o \
            menu.o minijeux.o outils.o param.o pomme.o qpg.o rapidos.o sauvegarde.o \
            trouvelemouton.o boss.o batum.o Aleatorium