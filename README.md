#include <stdio.h>
#include <string.h>

struct Territorio {
    char nome[30];
    char cor[10];
    int tropas;
};
int main() {
    struct Territorio territorios[5] = {
        {"America", "Azul", 3},
        {"Europa", "Amarelo", 4},
        {"Africa", "Verde", 2},
        {"Asia", "Vermelho", 4},
        {"Oceania", "Roxo", 1}
    };
    printf("=== DADOS DOS TERRITORIOS ===\n\n");

    for (int i = 0; i < 5; i++) {
        printf("Territorio %d:\n", i + 1);
        printf("Nome: %s\n", territorios[i].nome);
        printf("Cor do exercito: %s\n", territorios[i].cor);
        printf("Quantidade de tropas: %d\n", territorios[i].tropas);
        printf("-----------------------------\n");
    }
    return 0;
}
