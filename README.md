# corrector-levenshtein-
Proyecto Final
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <string.h>

#define TAMTOKEN 50
#define MAX_PALABRAS 30000
#define MAX_SUGERENCIAS 6000

int esLetraNumero(char c) {
    if (c >= 'a' && c <= 'z') return 1;
    if (c >= 'A' && c <= 'Z') return 1;
    if (c >= '0' && c <= '9') return 1;
    if (c == 'ñ' || c == 'Ñ') return 1;
    if (c == 'á' || c == 'é' || c == 'í' || c == 'ó' || c == 'ú') return 1;
    if (c == 'Á' || c == 'É' || c == 'Í' || c == 'Ó' || c == 'Ú') return 1;
    return 0;
}

void minus(char* s) {
    for (int i = 0; s[i]; i++)
        if (s[i] >= 'A' && s[i] <= 'Z') s[i] += 32;
}

void Diccionario(char* szNombre, char szPalabras[][TAMTOKEN], int iEstadisticas[], int& iNumElementos) {
    FILE* f = fopen(szNombre, "r");
    iNumElementos = 0;
    if (!f) return;

    char buffer[300];
    char palabra[TAMTOKEN];

    while (fscanf(f, "%299s", buffer) != EOF) {
        int n = strlen(buffer);
        int i = 0;

        while (i < n) {
            int k = 0;
            while (i < n && !esLetraNumero(buffer[i]) && buffer[i] != '/') {
                palabra[0] = buffer[i];
                palabra[1] = '\0';
                minus(palabra);

                int l = 0, r = iNumElementos - 1, pos = -1;
                while (l <= r) {
                    int m = (l + r) / 2;
                    int c = strcmp(palabra, szPalabras[m]);
                    if (!c) { pos = m;break; }
                    if (c > 0)l = m + 1; else r = m - 1;
                }
                if (pos != -1) iEstadisticas[pos]++;
                else {
                    for (int m = iNumElementos;m > l;m--) {
                        strcpy(szPalabras[m], szPalabras[m - 1]);
                        iEstadisticas[m] = iEstadisticas[m - 1];
                    }
                    strcpy(szPalabras[l], palabra);
                    iEstadisticas[l] = 1;
                    iNumElementos++;
                }
                i++;
            }

            if (i >= n) break;

            if (buffer[i] == '/' && i + 1 < n && buffer[i + 1] == '/') {
                int j = i;
                palabra[0] = '/';
                palabra[1] = '/';
                int t = 2;
                j += 2;
                while (j < n && (esLetraNumero(buffer[j]) || buffer[j] == '/')) {
                    if (t < TAMTOKEN - 1) palabra[t++] = buffer[j];
                    j++;
                }
                palabra[t] = '\0';
                minus(palabra);

                int l = 0, r = iNumElementos - 1, pos = -1;
                while (l <= r) {
                    int m = (l + r) / 2;
                    int c = strcmp(palabra, szPalabras[m]);
                    if (!c) { pos = m;break; }
                    if (c > 0)l = m + 1; else r = m - 1;
                }
                if (pos != -1) iEstadisticas[pos]++;
                else {
                    for (int m = iNumElementos;m > l;m--) {
                        strcpy(szPalabras[m], szPalabras[m - 1]);
                        iEstadisticas[m] = iEstadisticas[m - 1];
                    }
                    strcpy(szPalabras[l], palabra);
                    iEstadisticas[l] = 1;
                    iNumElementos++;
                }

                i = j;
                continue;
            }

            if (esLetraNumero(buffer[i])) {
                int j = i, t = 0;
                while (j < n&& esLetraNumero(buffer[j])) {
                    if (t < TAMTOKEN - 1) palabra[t++] = buffer[j];
                    j++;
                }
                palabra[t] = '\0';
                minus(palabra);

                int l = 0, r = iNumElementos - 1, pos = -1;
                while (l <= r) {
                    int m = (l + r) / 2;
                    int c = strcmp(palabra, szPalabras[m]);
                    if (!c) { pos = m;break; }
                    if (c > 0)l = m + 1; else r = m - 1;
                }
                if (pos != -1) iEstadisticas[pos]++;
                else {
                    for (int m = iNumElementos;m > l;m--) {
                        strcpy(szPalabras[m], szPalabras[m - 1]);
                        iEstadisticas[m] = iEstadisticas[m - 1];
                    }
                    strcpy(szPalabras[l], palabra);
                    iEstadisticas[l] = 1;
                    iNumElementos++;
                }

                i = j;
                continue;
            }

            i++;
        }
    }

    fclose(f);
}

int busquedaBinaria(char* palabra, char szPalabras[][TAMTOKEN], int n) {
    int l = 0, r = n - 1;
    while (l <= r) {
        int m = (l + r) / 2;
        int c = strcmp(palabra, szPalabras[m]);
        if (!c)return m;
        if (c > 0)l = m + 1; else r = m - 1;
    }
    return -1;
}

void agregarSugerencia(char* candidata, char szPalabrasSugeridas[][TAMTOKEN], int& iNumSugeridas) {
    if (iNumSugeridas >= MAX_SUGERENCIAS) return;
    strcpy(szPalabrasSugeridas[iNumSugeridas], candidata);
    iNumSugeridas++;
}

void ClonaPalabras(char* szPalabraLeida, char szPalabrasSugeridas[][TAMTOKEN], int& iNumSugeridas) {
    iNumSugeridas = 0;
    char temp[TAMTOKEN];
    int len = strlen(szPalabraLeida);

    char alfabeto[] = "abcdefghijklmnopqrstuvwxyzñáéíóú";
    int ta = strlen(alfabeto);

    agregarSugerencia(szPalabraLeida, szPalabrasSugeridas, iNumSugeridas);

    for (int i = 0;i < len;i++) {
        int k = 0;
        for (int j = 0;j < len;j++)
            if (i != j)temp[k++] = szPalabraLeida[j];
        temp[k] = '\0';
        if (k > 0) agregarSugerencia(temp, szPalabrasSugeridas, iNumSugeridas);
    }

    for (int i = 0;i < len - 1;i++) {
        strcpy(temp, szPalabraLeida);
        char c = temp[i];
        temp[i] = temp[i + 1];
        temp[i + 1] = c;
        agregarSugerencia(temp, szPalabrasSugeridas, iNumSugeridas);
    }

    for (int i = 0;i < len;i++) {
        for (int j = 0;j < ta;j++) {
            strcpy(temp, szPalabraLeida);
            temp[i] = alfabeto[j];
            agregarSugerencia(temp, szPalabrasSugeridas, iNumSugeridas);
        }
    }

    for (int i = 0;i <= len;i++) {
        for (int j = 0;j < ta;j++) {
            int k = 0;
            for (int m = 0;m < i;m++)temp[k++] = szPalabraLeida[m];
            temp[k++] = alfabeto[j];
            for (int m = i;m < len;m++)temp[k++] = szPalabraLeida[m];
            temp[k] = '\0';
            agregarSugerencia(temp, szPalabrasSugeridas, iNumSugeridas);
        }
    }

    char aux[TAMTOKEN];
    for (int i = 0;i < iNumSugeridas - 1;i++) {
        for (int j = 0;j < iNumSugeridas - i - 1;j++) {
            if (strcmp(szPalabrasSugeridas[j], szPalabrasSugeridas[j + 1]) > 0) {
                strcpy(aux, szPalabrasSugeridas[j]);
                strcpy(szPalabrasSugeridas[j], szPalabrasSugeridas[j + 1]);
                strcpy(szPalabrasSugeridas[j + 1], aux);
            }
        }
    }
}

void ListaCandidatas(char szPalabrasSugeridas[][TAMTOKEN], int iNumSugeridas,
    char szPalabras[][TAMTOKEN], int iEstadisticas[],
    int iNumElementos, char szListaFinal[][TAMTOKEN],
    int iPesos[], int& iNumLista) {

    iNumLista = 0;

    for (int i = 0;i < iNumSugeridas;i++) {
        int pos = busquedaBinaria(szPalabrasSugeridas[i], szPalabras, iNumElementos);
        if (pos != -1) {
            int ex = 0;
            for (int k = 0;k < iNumLista;k++) {
                if (!strcmp(szListaFinal[k], szPalabras[pos])) {
                    ex = 1; break;
                }
            }
            if (!ex) {
                strcpy(szListaFinal[iNumLista], szPalabras[pos]);
                iPesos[iNumLista] = iEstadisticas[pos];
                iNumLista++;
            }
        }
    }

    char aux[TAMTOKEN];
    int tp;

    for (int i = 0;i < iNumLista - 1;i++) {
        for (int j = 0;j < iNumLista - i - 1;j++) {
            if (iPesos[j] < iPesos[j + 1]) {
                strcpy(aux, szListaFinal[j]);
                strcpy(szListaFinal[j], szListaFinal[j + 1]);
                strcpy(szListaFinal[j + 1], aux);

                tp = iPesos[j];
                iPesos[j] = iPesos[j + 1];
                iPesos[j + 1] = tp;
            }
        }
    }
}
