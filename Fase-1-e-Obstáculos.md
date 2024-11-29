# Fase

![Captura de tela 2024-11-29 110750](https://github.com/user-attachments/assets/907f3149-33f6-4541-afe4-c4cc4d32cff0)

## Referência

![cena 1](https://github.com/user-attachments/assets/cd5e2f54-28a5-4690-8c3b-e8120ca6dd16)


# Obstáculos

- Carros

![Captura_de_tela_2024-11-29_111654-removebg-preview](https://github.com/user-attachments/assets/91bcfaf0-cc54-4ba2-a2fd-b5c3d26769ab)

- Caminhões
 
![Captura_de_tela_2024-11-29_111443-removebg-preview](https://github.com/user-attachments/assets/f6e5ef74-8ad3-46a2-96c5-98fe288e12c1)


## Códigos

### Código carro

``` C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Carro : MonoBehaviour
{
    public Vector3 pos;
    public GameObject objetoMov;
    public int n;// Start is called before the first frame update
    public GameObject parede;
    
    void FixedUpdate()
    {
        if (objetoMov.name == "Carro")
        {
            transform.Translate(15f, 0, 0);
            
        }
        if (objetoMov.name == "Tronco" )
        {
            transform.Translate(0, 5f, 0);
            
        }
        if(objetoMov.name == "Cilindro")
        {
            transform.Translate(0, 1f ,0);

            
        }
        if (objetoMov.name == "Dardo")
        {
            transform.Translate(0, 2f, 0);
            
        }
    }

    void OnCollisionEnter(Collision collider)
    {
        if (objetoMov.name == "Carro")
        {
            if (collider.gameObject.tag == "Delete")
            {
                pos = GameObject.Find($"NascimentoCarro{n}").transform.position;
                transform.position = pos;

            }

        }
        else if (objetoMov.name == "Tronco")
        {

            if (collider.gameObject.tag == "FimMapa")
            {
                pos = GameObject.Find($"Raiz{n}").transform.position;

                transform.position = pos;
            }
        }
        else if (objetoMov.name == "Cilindro")
        {
            if (collider.gameObject == parede) 
            {
                

                pos = GameObject.Find($"Retorno{n}").transform.position;

                transform.position = pos;
            }
        }
        else if (objetoMov.name == "Dardo")
        {
            if (collider.gameObject == parede)
            {
                pos = GameObject.Find($"BalaNasce{n}").transform.position;
                
                transform.position = pos;
            }
        }
    }
}
```
- Este script controla os carros em movimento contínuo ao longo do eixo x. Ele começa em uma posição determinada por um objeto de "nascimento" cujo nome inclui um índice (i), e sempre que o caminhão colide com um objeto marcado com a tag "Delete", ele retorna à sua posição inicial. O movimento do caminhão é controlado pela função transform.Translate, e a posição inicial é definida no Start(). Esse tipo de comportamento pode ser útil em jogos onde o caminhão (ou objeto) precisa se mover de forma constante e ser reiniciado após colisões específicas.

***

### Código caminhão

``` C# 
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class truckMov : MonoBehaviour
{
    Vector3 posTruck;
    public int i; // Start is called before the first frame update

    void Start()
    {
        posTruck = GameObject.Find($"NascimentoTruck{i}").transform.position;
    }




    // Update is called once per frame
    void FixedUpdate()
    {
        transform.Translate(15f, 0, 0);
    }







    void OnCollisionEnter(Collision collider)
    {
        if (collider.gameObject.tag == "Delete")
        {
            transform.position = posTruck;

        }
    }
}
```

- Este script controla os veiculos grandes (ou objeto similar) em movimento contínuo ao longo do eixo x. Ele começa em uma posição determinada por um objeto de "nascimento" cujo nome inclui um índice (i), e sempre que o caminhão colide com um objeto marcado com a tag "Delete", ele retorna à sua posição inicial. O movimento do caminhão é controlado pela função transform.Translate, e a posição inicial é definida no Start(). Esse tipo de comportamento pode ser útil em jogos onde o caminhão (ou objeto) precisa se mover de forma constante e ser reiniciado após colisões específicas.