# Fase
## Ideia
## Códigos

# Obstáculos - ZibZib

![WhatsApp_Image_2024-10-26_at_18 00 36-removebg-preview](https://github.com/user-attachments/assets/81b6c598-90d2-43fc-8ad6-e2a1070eae0e)

## Ideias 
## Códigos

### Movimentação aliens
``` C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class PontosMOValien : MonoBehaviour
{
    public Transform[] locaisCaminho;  // array de Transform que armazena os diferentes pontos do caminho que os policiais irao seguir
    public float velocidade; // velocidade com que os policiais se movem
    private int localAtual = 0;  // indice que acompanha o ponto de destino atual no array locaisCaminho


    void Start()
    {

    }


    void Update()
    {
        if (localAtual < locaisCaminho.Length) //  verifica se o policial ainda nao atingiu o ultimo ponto do caminho
        {
            Vector3 direction = (locaisCaminho[localAtual].position - transform.position).normalized; // calcula a direcao do proximo ponto no caminho, subtraindo a posicao atual do policial da posicao do proximo ponto
            transform.position += direction * velocidade * Time.deltaTime; // move o policial na direcao calculada, com base na sua velocidade e no tempo
            transform.LookAt(locaisCaminho[localAtual]); // faz o policial "olhar" para o proximo ponto no caminho

            if (Vector3.Distance(transform.position, locaisCaminho[localAtual].position) < 1f) // verifica se o policial esta a uma distancia menor que 1 unidade do ponto atual no caminho (se ele esta perto o suficiente para considerar que chegou ao destino)
            {
                localAtual++; //  incrementa o indice localAtual para mover o policial para o proximo ponto do caminho
                if (localAtual == locaisCaminho.Length) // se o policial atingir o ultimo ponto do caminho, redefine o indice para 0, volta pro primeiro ponto
                {
                    localAtual = 0;
                }
            }
        }
    }
}
```
