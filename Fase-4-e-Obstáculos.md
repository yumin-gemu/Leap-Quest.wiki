# Fase

![WhatsApp Image 2024-11-29 at 11 34 02](https://github.com/user-attachments/assets/34b752ff-acdf-48e4-b9f5-225635248a3b)

![Captura de tela 2024-11-29 114342](https://github.com/user-attachments/assets/d7f138fc-6a1e-4f90-893a-b6395f575a7c)

## Ideia

![cena 4](https://github.com/user-attachments/assets/60b5119a-82cd-4e16-8b1b-f7df4b93ba5b)



## Códigos

``` C#
using UnityEngine;

public class Coleta : MonoBehaviour
{
    public int nummosca = 0;
    int quantidade = 1;
    public GameObject Paredes;

    void Somarmosca()
    {
        nummosca++;    
    }

    public void FixedUpdate()
    {
        if (nummosca > 4)
        {
            Destroy(Paredes);
        }
    }

    private void OnTriggerEnter (Collider other)
    {
        if (other.name == "Simbolo")
        { 
            other.gameObject.SetActive(false);
        }
        else if (other.name == "mosca")
        {
            Debug.Log("Objeto coletado! ");
            other.gameObject.SetActive(false);
            Somarmosca();
        }
    }

}
```
- **O script Coleta gerencia a coleta de "moscas" em um jogo e a remoção de "paredes" após o jogador coletar um número específico de moscas. Ele também interage com objetos do tipo "Simbolo", desativando-os quando o jogador os coleta. O contador de moscas (nummosca) é central para o progresso do jogo, levando à destruição de obstáculos após a coleta de um número suficiente de objetos.**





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
    public Transform[] locaisCaminho;  // array de Transform que armazena os diferentes pontos do caminho que os aliens irao seguir
    public float velocidade; // velocidade com que os policiais se movem
    private int localAtual = 0;  // indice que acompanha o ponto de destino atual no array locaisCaminho


    void Start()
    {

    }


    void Update()
    {
        if (localAtual < locaisCaminho.Length) //  verifica se os aliens ainda nao atingiu o ultimo ponto do caminho
        {
            Vector3 direction = (locaisCaminho[localAtual].position - transform.position).normalized; // calcula a direcao do proximo ponto no caminho, subtraindo a posicao atual do alien da posicao do proximo ponto
            transform.position += direction * velocidade * Time.deltaTime; // move o alien na direcao calculada, com base na sua velocidade e no tempo
            transform.LookAt(locaisCaminho[localAtual]); // faz o alien "olhar" para o proximo ponto no caminho

            if (Vector3.Distance(transform.position, locaisCaminho[localAtual].position) < 1f) // verifica se o alien esta a uma distancia menor que 1 unidade do ponto atual no caminho (se ele esta perto o suficiente para considerar que chegou ao destino)
            {
                localAtual++; //  incrementa o indice localAtual para mover o alien para o proximo ponto do caminho
                if (localAtual == locaisCaminho.Length) // se o alien atingir o ultimo ponto do caminho, redefine o indice para 0, volta pro primeiro ponto
                {
                    localAtual = 0;
                }
            }
        }
    }
}
```
- **Este script cria um movimento cíclico de um alien entre vários pontos definidos em um caminho. O alien se move de ponto a ponto, olhando para a direção do próximo ponto à medida que avança. Quando o alien chega ao último ponto, ele retorna ao primeiro ponto e reinicia o ciclo. Isso pode ser útil para criar padrões de movimento, como patrulhamento ou movimento circular.**

### Visão dos Aliens

``` C#
using System.Collections;
using System.Collections.Generic;
using UnityEditor.SearchService;
using UnityEngine;
using UnityEngine.SceneManagement;


public class visaoAlien : MonoBehaviour
{
    public Light spotLight; // referência à luz usada para representar a visão do alien
    public float areaDetectar; // distância máxima em que o alien pode detectar o jogador
    public GameObject player; // referência ao objeto do jogador
    public LayerMask LayersBloqueadas; //  máscara de camadas que define os obstáculos que podem bloquear a visão do alien

    void Start()
    {
        spotLight.color = Color.white;
    }




    void Update()
    {
        Vector3 directionToPlayer = player.GetComponent<Transform>().position - transform.position; // calcula a direção do alien até o jogador subtraindo a posição do alien da posição do jogador

        float angleToPlayer = Vector3.Angle(transform.forward, directionToPlayer); // calcula o ângulo entre a direção para onde o alien está olhando (transform.forward) e a direção até o jogador

        if (angleToPlayer < spotLight.spotAngle / 2 && directionToPlayer.magnitude <= areaDetectar) // verifica se o jogador está dentro do cone de visão do holofote e dentro da distância máxima de detecção
        {
            if (!Physics.Linecast(transform.position, player.GetComponent<Transform>().position, LayersBloqueadas)) // verifica se há algum obstáculo entre o alien e jogador
            {
                spotLight.color = Color.red; // quando pego muda pra vermelho
                player.GetComponent<mov>().enabled = false; // desativa o script que controla o movimento do jogador
                player.GetComponent<Rigidbody>().isKinematic = true; // torna o corpo do jogador cinemático
                GetComponent<PontosMOValien>().velocidade = 0; // ajusta a velocidade do alien para zero, parando-o após detectar o jogador
                Invoke("aparecerGameOver", 0); //  chama o método aparecerGameOver() após 2 segundos, para exibir a tela de Game Over
            }
        }
        else
        {
            spotLight.color = Color.white; // se o jogador não for detectado, a cor do holofote permanece branca
        }
    }

    void aparecerGameOver()
    {
        SceneManager.LoadScene("TelaMorte");
        Cursor.lockState = CursorLockMode.None;
    }
}
```
- **Este script simula o comportamento de um alien que tem uma visão representada por uma luz de foco (spotlight). Quando o jogador entra na área de detecção do alien e não há obstáculos entre eles, o alien detecta o jogador, muda a cor da luz para vermelho e desativa o movimento do jogador. Isso termina com o carregamento de uma cena de "Game Over". O alien usa um cone de visão e verifica se o jogador está dentro da área de visão e se há alguma obstrução no caminho antes de realizar essas ações.**