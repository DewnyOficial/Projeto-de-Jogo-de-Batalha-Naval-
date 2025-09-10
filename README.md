# Projeto-de-Jogo-de-Batalha-Naval-

#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#define TAMANHO 5
#define TENTATIVAS 5

void mostrarTabuleiro(char tabuleiro[TAMANHO][TAMANHO]) {
    printf("\n   0 1 2 3 4\n");
    for (int i = 0; i < TAMANHO; i++) {
        printf("%d  ", i);
        for (int j = 0; j < TAMANHO; j++) {
            printf("%c ", tabuleiro[i][j]);
        }
        printf("\n");
    }
}

int main() {
    char tabuleiro[TAMANHO][TAMANHO];
    int navioLinha, navioColuna;
    int linha, coluna;
    int acertou = 0;

    // Inicializa o tabuleiro com água
    for (int i = 0; i < TAMANHO; i++) {
        for (int j = 0; j < TAMANHO; j++) {
            tabuleiro[i][j] = '~';
        }
    }

    // Sorteia posição do navio
    srand(time(NULL));
    navioLinha = rand() % TAMANHO;
    navioColuna = rand() % TAMANHO;

    printf("=== BATALHA NAVAL ===\n");
    printf("O tabuleiro é %dx%d. Você tem %d tentativas!\n", TAMANHO, TAMANHO, TENTATIVAS);

    for (int t = 1; t <= TENTATIVAS; t++) {
        mostrarTabuleiro(tabuleiro);

        printf("\nTentativa %d\n", t);
        printf("Digite a linha (0-%d): ", TAMANHO - 1);
        scanf("%d", &linha);
        printf("Digite a coluna (0-%d): ", TAMANHO - 1);
        scanf("%d", &coluna);

        if (linha == navioLinha && coluna == navioColuna) {
            printf("\n💥 BOOM! Você afundou o navio!\n");
            tabuleiro[linha][coluna] = 'X';
            acertou = 1;
            break;
        } else if (linha >= 0 && linha < TAMANHO && coluna >= 0 && coluna < TAMANHO) {
            if (tabuleiro[linha][coluna] == 'O') {
                printf("⚠️ Você já tentou essa posição.\n");
            } else {
                printf("🌊 Errou! O navio não está aí.\n");
                tabuleiro[linha][coluna] = 'O';
            }
        } else {
            printf("❌ Fora do tabuleiro! Perdeu a vez.\n");
        }
    }

    if (!acertou) {
        printf("\n😢 Fim de jogo! Suas tentativas acabaram.\n");
        printf("O navio estava em (%d, %d).\n", navioLinha, navioColuna);
    }

    mostrarTabuleiro(tabuleiro);

    return 0;
}
