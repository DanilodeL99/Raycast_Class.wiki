# Descrição do Código

---

### `Target.cs`

```csharp
using UnityEngine;

public class Target : MonoBehaviour
{
    private Renderer rend;
    private Color corOriginal;

    public float tempoDeVida = 8f;

    void Start()
    {
        rend = GetComponent<Renderer>();

        if (rend != null)
        {
            corOriginal = rend.material.color;
        }

        Destroy(gameObject, tempoDeVida);
    }

    public void MudarCor(Color novaCor)
    {
        if (rend != null)
        {
            rend.material.color = novaCor;
        }
    }

    public void VoltarCor()
    {
        if (rend != null)
        {
            rend.material.color = corOriginal;
        }
    }
}
```

### Descrição
Esse script foi colocado no prefab do alvo e serve para controlar o comportamento visual e o tempo de vida dele.

A variável `rend` guarda o componente `Renderer`, que é responsável pela aparência do objeto na cena. A variável `corOriginal` armazena a cor inicial do alvo, para que ela possa ser restaurada depois, se necessário. Já a variável `tempoDeVida` define por quanto tempo o alvo ficará ativo antes de ser destruído automaticamente.

No método `Start()`, o script pega o `Renderer` do objeto com `GetComponent<Renderer>()`. Se o componente existir, a cor original é salva na variável `corOriginal`. Em seguida, o objeto é destruído depois do tempo definido em `tempoDeVida`, usando `Destroy(gameObject, tempoDeVida)`.

A função `MudarCor(Color novaCor)` altera a cor do alvo quando ele recebe o efeito do `SphereCast`. A função `VoltarCor()` retorna o alvo para a cor original caso seja necessário restaurar sua aparência.

Esse script ajuda a deixar os alvos mais organizados e com comportamento próprio dentro do jogo.

---

### `TargetSpawner.cs`

```csharp
using UnityEngine;

public class TargetSpawner : MonoBehaviour
{
    public GameObject targetPrefab;
    public Transform player;

    public float intervalo = 1f;
    public float distanciaMinima = 5f;
    public float distanciaMaxima = 12f;
    public float ladoMaximo = 4f;
    public float alturaSpawn = 1.5f;

    public int maxTargets = 8;

    void Start()
    {
        InvokeRepeating("SpawnTarget", 1f, intervalo);
    }

    void SpawnTarget()
    {
        if (ScoreManager.instance != null && ScoreManager.instance.acabou)
        {
            CancelInvoke("SpawnTarget");
            return;
        }

        if (targetPrefab == null || player == null)
            return;

        Target[] alvosAtivos = FindObjectsByType<Target>();
        if (alvosAtivos.Length >= maxTargets)
            return;

        float frente = Random.Range(distanciaMinima, distanciaMaxima);
        float lado = Random.Range(-ladoMaximo, ladoMaximo);

        Vector3 posicao = player.position;
        posicao += player.forward * frente;
        posicao += player.right * lado;
        posicao += Vector3.up * alturaSpawn;

        Instantiate(targetPrefab, posicao, Quaternion.identity);
    }
}
```

### Descrição 
Esse script é responsável por criar os alvos automaticamente durante a partida.

A variável `targetPrefab` recebe o prefab do alvo que será instanciado. A variável `player` guarda a referência do jogador, porque os alvos precisam nascer sempre na frente dele. As variáveis `intervalo`, `distanciaMinima`, `distanciaMaxima`, `ladoMaximo` e `alturaSpawn` servem para controlar a frequência do spawn e a posição em que os alvos vão aparecer. A variável `maxTargets` limita a quantidade de alvos ativos na cena.

No método `Start()`, o script usa `InvokeRepeating()` para chamar o método `SpawnTarget()` em intervalos regulares.

No método `SpawnTarget()`, o primeiro teste verifica se a partida já acabou. Se o tempo chegou a zero, o spawn é cancelado com `CancelInvoke("SpawnTarget")`. Depois disso, o script verifica se o prefab e o jogador foram atribuídos corretamente. Em seguida, ele conta quantos alvos já existem na cena com `FindObjectsByType<Target>()`. Se o número de alvos já estiver no limite, nada é criado.

Caso ainda seja possível gerar mais um alvo, o código calcula uma posição aleatória na frente do jogador. Ele usa `player.forward` para garantir que o alvo nasça à frente, `player.right` para variar lateralmente e `Vector3.up` para ajustar a altura.

Por fim, o alvo é criado com `Instantiate(targetPrefab, posicao, Quaternion.identity)`.

Esse script substitui a necessidade de pontos de spawn manuais e deixa a cena mais dinâmica.

---

### `ScoreManager.cs`

```csharp
using UnityEngine;
using TMPro;

public class ScoreManager : MonoBehaviour
{
    public static ScoreManager instance;

    public TMP_Text scoreText;
    public TMP_Text timeText;

    private int score = 0;
    public float tempo = 60f;

    public bool acabou = false;

    void Awake()
    {
        instance = this;
        AtualizarTexto();
    }

    void Update()
    {
        if (acabou)
            return;

        if (tempo > 0)
        {
            tempo -= Time.deltaTime;

            if (tempo <= 0)
            {
                tempo = 0;
                acabou = true;
            }

            AtualizarTexto();
        }
    }

    public void AddScore(int pontos)
    {
        if (acabou)
            return;

        score += pontos;
        AtualizarTexto();
    }

    void AktualizarTexto()
    {
        if (scoreText != null)
            scoreText.text = "Pontos: " + score;

        if (timeText != null)
            timeText.text = "Tempo: " + Mathf.CeilToInt(tempo);
    }
}
```

### Descrição 
Esse script controla a pontuação e o tempo da partida.

A variável `instance` permite que outros scripts acessem esse gerenciador com mais facilidade. As variáveis `scoreText` e `timeText` recebem os textos do HUD que mostram a pontuação e o tempo. A variável `score` guarda a pontuação atual. A variável `tempo` define o tempo total da partida. Já a variável `acabou` indica se a rodada terminou ou não.

No método `Awake()`, a instância atual é atribuída à variável `instance`, e a interface é atualizada logo no início com `AtualizarTexto()`.

No método `Update()`, o tempo vai sendo reduzido enquanto a partida estiver ativa. Quando o tempo chega a zero, a variável `acabou` passa a ser verdadeira, encerrando a rodada.

A função `AddScore(int pontos)` soma pontos quando o jogador acerta um alvo. Porém, ela só funciona enquanto a partida ainda não terminou. A função `AtualizarTexto()` altera os textos da tela para mostrar os valores corretos de pontuação e tempo.

Esse script foi feito para organizar a lógica da partida e controlar o fim do jogo.

---

### `AimLabRayController.cs`

```csharp
using UnityEngine;

public class AimLabRayController : MonoBehaviour
{
    public float distancia = 100f;
    public float raioSphere = 0.4f;
    public float raioArea = 2f;

    public Material marcadorMaterial;

    private Camera cam;

    void Start()
    {
        cam = Camera.main;
    }

    void Update()
    {
        if (cam == null)
            return;

        Ray ray = new Ray(cam.transform.position, cam.transform.forward);

        if (Input.GetMouseButtonDown(0))
        {
            TiroNormal(ray);
        }

        if (Input.GetMouseButtonDown(1))
        {
            TiroEspecial(ray);
        }

        if (Input.GetKeyDown(KeyCode.K))
        {
            Scanner(ray);
        }
    }

    void TiroNormal(Ray ray)
    {
        RaycastHit hit;

        if (Physics.Raycast(ray, out hit, distancia))
        {
            Target alvo = hit.collider.GetComponentInParent<Target>();

            if (alvo != null)
            {
                if (ScoreManager.instance != null)
                {
                    ScoreManager.instance.AddScore(1);
                }

                Destroy(alvo.gameObject);
            }
        }
    }

    void TiroEspecial(Ray ray)
    {
        RaycastHit hit;

        if (Physics.SphereCast(ray, raioSphere, out hit, distancia))
        {
            Collider[] objetos = Physics.OverlapSphere(hit.point, raioArea);

            foreach (Collider obj in objetos)
            {
                Target alvo = obj.GetComponentInParent<Target>();

                if (alvo != null)
                {
                    alvo.MudarCor(Color.red);
                }
            }
        }
    }

    void Scanner(Ray ray)
    {
        RaycastHit[] hits = Physics.RaycastAll(ray, distancia);

        foreach (RaycastHit hit in hits)
        {
            Target alvo = hit.collider.GetComponentInParent<Target>();

            if (alvo != null)
            {
                CriarMarcador(hit.point);
            }
        }
    }

    void CriarMarcador(Vector3 posicao)
    {
        GameObject cubo = GameObject.CreatePrimitive(PrimitiveType.Cube);
        cubo.transform.position = posicao + Vector3.up * 0.2f;
        cubo.transform.localScale = Vector3.one * 0.2f;

        Collider col = cubo.GetComponent<Collider>();
        if (col != null)
        {
            Destroy(col);
        }

        Renderer rend = cubo.GetComponent<Renderer>();

        if (marcadorMaterial != null)
        {
            rend.material = marcadorMaterial;
        }
        else
        {
            rend.material.color = Color.blue;
        }

        Destroy(cubo, 2f);
    }
}
```

### Descrição

Esse script é o principal do projeto, porque ele controla os três tipos de raycast usados na cena.

A variável `distancia` define o alcance dos raios. A variável `raioSphere` define o tamanho do `SphereCast`. A variável `raioArea` define a área de efeito do disparo especial. A variável `marcadorMaterial` pode ser usada para aplicar um material ao cubo criado pelo scanner. A variável `cam` guarda a câmera principal da cena.

No método `Start()`, o script pega a câmera principal com `Camera.main`.

No método `Update()`, o código cria um `Ray` saindo da posição da câmera e indo na direção em que ela está olhando. Depois disso, ele verifica os comandos do jogador:
*   **Botão esquerdo do mouse:** chama `TiroNormal()`;
*   **Botão direito do mouse:** chama `TiroEspecial()`;
*   **Tecla K:** chama `Scanner()`.

A função `TiroNormal()` usa `Physics.Raycast()` para detectar um alvo diretamente na direção da mira. Se o alvo for encontrado, ele é destruído e a pontuação aumenta em 1 ponto.

A função `TiroEspecial()` usa `Physics.SphereCast()` para simular um disparo com área. Quando o `SphereCast` encontra uma colisão, o script usa `Physics.OverlapSphere()` para procurar objetos próximos ao ponto atingido. Se algum alvo estiver na área, ele muda de cor para vermelho.

A função `Scanner()` usa `Physics.RaycastAll()` para detectar todos os alvos atingidos pelo raio. Para cada colisão válida, o script chama `CriarMarcador()`.

A função `CriarMarcador()` cria um cubo primitivo com `GameObject.CreatePrimitive(PrimitiveType.Cube)`, posiciona o objeto no ponto da colisão, aplica o material ou a cor azul e destrói o cubo depois de alguns segundos.

Esse script demonstra de forma prática o uso dos três tipos de raycast exigidos na atividade.

## Explicação Geral da Relação Entre os Scripts

Os scripts funcionam juntos para formar a jogabilidade da cena:

*   **`TargetSpawner.cs`**: cria os alvos automaticamente.
*   **`Target.cs`**: controla o comportamento visual e o tempo de vida dos alvos.
*   **`ScoreManager.cs`**: cuida da pontuação, do tempo e do fim da partida.
*   **`AimLabRayController.cs`**: executa os raycasts e define as ações de cada disparo.

Assim, cada script tem uma função específica e todos juntos montam o mini campo de tiro da atividade.


