# Fase

![Captura de tela 2024-11-29 115817](https://github.com/user-attachments/assets/49013291-7627-4f1c-a29f-e162d035dcff)


## Ideia

![cena 2](https://github.com/user-attachments/assets/a0a7eec1-f248-43e8-bcd1-ff672862d57f)


# Obstáculos

- Tronco

![image-removebg-preview (1)](https://github.com/user-attachments/assets/dfa51b38-72ab-4700-ad72-ee08bd136f50)


- Pedra

![image-removebg-preview (3)](https://github.com/user-attachments/assets/61bbb931-43ae-4d9c-9931-9ab4b5663944)


## Códigos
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

- **Este script controla os Troncos em movimento contínuo ao longo do eixo x. Ele começa em uma posição determinada por um objeto de "nascimento" cujo nome inclui um índice (i), e sempre que o caminhão colide com um objeto marcado com a tag "Delete", ele retorna à sua posição inicial. O movimento do caminhão é controlado pela função transform.Translate, e a posição inicial é definida no Start(). Esse tipo de comportamento pode ser útil em jogos onde o caminhão (ou objeto) precisa se mover de forma constante e ser reiniciado após colisões específicas.**