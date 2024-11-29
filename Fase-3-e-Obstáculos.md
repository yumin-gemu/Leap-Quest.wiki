# Fase

![Captura de tela 2024-11-29 113543](https://github.com/user-attachments/assets/1cc5e206-ac26-477b-9e9d-9b30988a23c0)

## Ideia

![cena 3](https://github.com/user-attachments/assets/f2947767-3f08-4499-80a9-6a67ef983d1e)


# Obstáculos

- Troncos

![image-removebg-preview (1)](https://github.com/user-attachments/assets/9db7700a-0833-457b-b40f-324eb45e76e0)

- Dardos

![image-removebg-preview (2)](https://github.com/user-attachments/assets/23c7864c-d2c4-4949-bd0a-c276840eee95)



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

- **Este script controla os Troncos e os Dardos em movimento contínuo ao longo do eixo x. Ele começa em uma posição determinada por um objeto de "nascimento" cujo nome inclui um índice (i), e sempre que o caminhão colide com um objeto marcado com a tag "Delete", ele retorna à sua posição inicial. O movimento do caminhão é controlado pela função transform.Translate, e a posição inicial é definida no Start(). Esse tipo de comportamento pode ser útil em jogos onde o caminhão (ou objeto) precisa se mover de forma constante e ser reiniciado após colisões específicas.**
