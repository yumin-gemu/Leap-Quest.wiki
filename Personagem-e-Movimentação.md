# Personagem

- Versão Final

![image-removebg-preview](https://github.com/user-attachments/assets/6f08fed9-165f-413e-88ff-36b8f3d0e77b)
 
## Ideias e referencias
### Ideias
- versão 1

![WhatsApp_Image_2024-11-29_at_10 14 43-removebg-preview](https://github.com/user-attachments/assets/97634ed6-9e6e-4de7-9133-46591c42fdde)

- Versão 2

![Captura_de_tela_2024-09-06_113213-removebg-preview](https://github.com/user-attachments/assets/258c9c8a-f7fa-4b14-a031-2dd4a18b46ff)

### Referencias

![fase 1](https://github.com/user-attachments/assets/e3a1ef9d-7c51-493e-9ae1-d1cc86ef7214)

- Roupa casual


# Movimentação e Pulo

## Animações


https://github.com/user-attachments/assets/68972a95-dc04-4b68-946f-4195141f155e



## Códigos

``` C#
using UnityEngine;

public class mov : MonoBehaviour
{
    private CharacterController controller;
    private Animator anim;
    public float speed = 200.0f; // Velocidade de movimento do personagem
    public float jumpForce = 5.0f; // Força do pulo
    public float fallMultiplier = 2.5f; // Aceleração para a descida
    public float lowJumpMultiplier = 2.0f; // Aceleração para pulos baixos
    private Rigidbody rb;
    private bool isGrounded;

    void Start()
    {
        // Obtém o componente Rigidbody do personagem
        rb = GetComponent<Rigidbody>();
        controller = GetComponent<CharacterController>();
        anim = GetComponent<Animator>();
    }

    void FixedUpdate()
    {
        // Vetor para armazenar a direção do movimento
        Vector3 move = Vector3.zero;

        // Variáveis para controle de movimento
        bool movingForward = Input.GetKey(KeyCode.W);
        bool movingBackward = Input.GetKey(KeyCode.S);
        bool movingLeft = Input.GetKey(KeyCode.A);
        bool movingRight = Input.GetKey(KeyCode.D);

        // Verifica combinações de teclas para detectar movimento diagonal e define a animação
        if (movingForward && movingRight)
        {
            move += transform.forward + transform.right; // Diagonal frente-direita
            anim.SetInteger("transition", 5); // Código da animação diagonal frente-direita
        }
        else if (movingForward && movingLeft)
        {
            move += transform.forward - transform.right; // Diagonal frente-esquerda
            anim.SetInteger("transition", 6); // Código da animação diagonal frente-esquerda
        }
        else if (movingBackward && movingRight)
        {
            move -= transform.forward - transform.right; // Diagonal trás-direita
            anim.SetInteger("transition", 7); // Código da animação diagonal trás-direita
        }
        else if (movingBackward && movingLeft)
        {
            move -= transform.forward + transform.right; // Diagonal trás-esquerda
            anim.SetInteger("transition", 8); // Código da animação diagonal trás-esquerda
        }
        else if (movingForward)
        {
            move += transform.forward; // Move para frente
            anim.SetInteger("transition", 1);
        }
        else if (movingBackward)
        {   
            move -= transform.forward; // Move para trás
            anim.SetInteger("transition", 2);
        }
        else if (movingLeft)
        {
            move -= transform.right; // Move para a esquerda
            anim.SetInteger("transition", 3);
        }
        else if (movingRight)
        {
            move += transform.right; // Move para a direita
            anim.SetInteger("transition", 4);
        }
        else
        {
            anim.SetInteger("transition", 0); // Nenhum movimento
        }

        // Ajusta a velocidade do movimento
        move = move.normalized * speed;

        // Move o personagem ajustando a velocidade do Rigidbody
        rb.velocity = new Vector3(move.x, rb.velocity.y, move.z);
    }

    void Update()
    {
        // Aplica o salto quando o personagem está no chão e o jogador pressiona espaço
        if (isGrounded && Input.GetKeyDown(KeyCode.Space))
        {
            rb.velocity = new Vector3(rb.velocity.x, jumpForce, rb.velocity.z);
        }

        // Aumenta a gravidade na descida para um salto mais fluido
        if (rb.velocity.y < 0)
        {
            rb.velocity += Vector3.up * Physics.gravity.y * (fallMultiplier - 1) * Time.deltaTime;
        }
        // Acelera a queda para pulos baixos se o jogador soltar o espaço
        else if (rb.velocity.y > 0 && !Input.GetKey(KeyCode.Space))
        {
            rb.velocity += Vector3.up * Physics.gravity.y * (lowJumpMultiplier - 1) * Time.deltaTime;
        }
        if(isGrounded == false){
           anim.SetInteger("transition", 9);
        }
    }

    // Verifica se o personagem está no chão usando colisões
    private void OnCollisionStay(Collision collision)
    {
        if (collision.gameObject.CompareTag("Ground"))
        {
            isGrounded = true;
        }
    }

    private void OnCollisionExit(Collision collision)
    {
        // Quando sair da colisão com o chão, considera que não está mais no chão
        if (collision.gameObject.CompareTag("Ground"))
        {
            isGrounded = false;
        }
    }
}
```

- Este script controla o movimento do personagem Leap, ele gerencia os deslocamentos nas direções principais e diagonais, além de tratar saltos, gravidade e animações associadas. A física é aplicada via Rigidbody, e o personagem só pode saltar quando está no chão, garantindo que os pulos sejam realistas. A lógica de animação está intimamente ligada aos estados de movimento, como andar para frente, para trás e diagonais.