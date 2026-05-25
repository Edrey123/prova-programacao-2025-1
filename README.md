# prova-programacao-2025-1

#include <stdio.h>
#include <string.h>

#define TAM 100

struct Categoria {
    int codigo;
    char nome[50];
};

struct Produto {
    int codigo;
    char titulo[100];
    char descricao[256];
    int categoria;
    int preco;
};

// Questão 1
void cadastrarCategoria(struct Categoria v[], int *qtd) {
    if (*qtd >= TAM) {
        printf("Nao eh possível cadastrar mais categorias.\n");
        return;
    }

    int codigo;
    int repetido;

    do {
        repetido = 0;

        printf("Digite o codigo da categoria: ");
        scanf("%d", &codigo);

        for (int i = 0; i < *qtd; i++) {
            if (v[i].codigo == codigo) {
                repetido = 1;
                printf("Codigo ja existente!\n");
            }
        }

    } while (repetido);

    v[*qtd].codigo = codigo;

    getchar();

    printf("Digite o nome da categoria: ");
    fgets(v[*qtd].nome, 50, stdin);

    v[*qtd].nome[strcspn(v[*qtd].nome, "\n")] = '\0';

    (*qtd)++;
}

// Questão 2
void imprimirCategorias(struct Categoria v[], int qtd) {
    for (int i = 0; i < qtd; i++) {
        printf("Codigo: %d\n", v[i].codigo);
        printf("Nome: %s\n\n", v[i].nome);
    }
}

// Função auxiliar
char* buscarNomeCategoria(struct Categoria vc[], int qtdCategorias, int codigo) {
    for (int i = 0; i < qtdCategorias; i++) {
        if (vc[i].codigo == codigo) {
            return vc[i].nome;
        }
    }

    return "Categoria nao encontrada";
}

// Questão 3
void imprimirProdutos(struct Produto vp[], int qtdProdutos,
                      struct Categoria vc[], int qtdCategorias) {

    for (int i = 0; i < qtdProdutos; i++) {

        printf("Codigo: %d\n", vp[i].codigo);
        printf("Titulo: %s\n", vp[i].titulo);
        printf("Descricao: %s\n", vp[i].descricao);

        printf("Categoria: %s\n",
               buscarNomeCategoria(vc, qtdCategorias, vp[i].categoria));

        printf("Preco: R$ %.2lf\n\n", vp[i].preco / 100.0);
    }
}

// Questão 4
void selectionSortPorDescricao(struct Produto v[], int qtd) {

    for (int i = 0; i < qtd - 1; i++) {

        int menor = i;

        for (int j = i + 1; j < qtd; j++) {

            if (strcmp(v[j].descricao, v[menor].descricao) < 0) {
                menor = j;
            }
        }

        if (menor != i) {
            struct Produto temp = v[i];
            v[i] = v[menor];
            v[menor] = temp;
        }
    }
}

// Questão 5
void buscaBinariaPorDescricao(struct Produto v[], int qtd, char *x) {

    int inicio = 0;
    int fim = qtd - 1;

    while (inicio <= fim) {

        int meio = (inicio + fim) / 2;

        int cmp = strcmp(v[meio].descricao, x);

        if (cmp == 0) {

            printf("Produto encontrado!\n");
            printf("Codigo: %d\n", v[meio].codigo);
            printf("Titulo: %s\n", v[meio].titulo);
            printf("Descricao: %s\n", v[meio].descricao);

            return;
        }

        if (cmp < 0) {
            inicio = meio + 1;
        } else {
            fim = meio - 1;
        }
    }

    printf("Produto nao encontrado.\n");
}
