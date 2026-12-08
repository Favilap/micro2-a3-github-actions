# ECommerceGRPC · repositorio base del curso (Asincrónico 3, Clases 5 y 6)

Microservicios Resilientes con .NET Core y AWS, Nivel 2 (CPIC, 2026). Es el sistema de la Clase 4 ya resuelto: gateway REST con JWT, servicios gRPC, mensajería con SNS y SQS (LocalStack), Polly y la saga del pedido.

## Qué hace el workflow

`.github/workflows/build.yml` corre en cada `push`: restaura, compila la solución y ejecuta `dotnet test` sobre `Pruebas/`.

| Prueba | Qué comprueba | Necesita el secreto |
|---|---|---|
| `Un_servicio_caido_recibe_un_intento_y_tres_reintentos` | El reintento de Polly del gateway | No |
| `Despues_de_varios_fallos_el_circuito_se_abre_y_falla_sin_llamar` | El circuit breaker del gateway | No |
| `El_gateway_firma_y_valida_un_token_con_el_secreto_JWT_CLAVE` | Que el token se firma con la clave del secreto | **Sí: `JWT_CLAVE`, 32 caracteres o más** |

Sin el secreto, el workflow queda en rojo con el mensaje `Falta el secreto JWT_CLAVE`. Los pasos para su fork están en la guía del Asincrónico 3, en Classroom.

## Probar en su máquina

```powershell
$env:JWT_CLAVE = "una-clave-local-de-32-caracteres-o-mas"
dotnet test Pruebas/ECommerceGRPC.Pruebas.csproj
```

Para levantar todo el sistema: en `Infrastructure`, `docker compose up -d --build`. Las claves de `appsettings.json` y de `docker-compose.yml` son de desarrollo local: nunca las use fuera de su máquina.

## Clase 5 · Pipeline de Pagos y despliegue Blue-Green

| Archivo | Qué hace |
|---|---|
| `.github/workflows/pagos.yml` | Pipeline de Pagos: prueba, publica la imagen en `ghcr.io/<usuario>/pagos-grpc`, hace el smoke test de la imagen y abre un issue de alerta si algo falla |
| `Despliegue/Desplegar-BlueGreen.ps1` | Despliega una imagen en la copia inactiva (azul o verde), la prueba, cambia el tráfico y hace rollback si los errores pasan del 5 % |
| `Despliegue/Probar-Trafico.ps1` | Tráfico continuo por el enrutador: cuenta cuántas solicitudes fallan durante el cambio |
| `Despliegue/Revertir.ps1` | Rollback manual a la otra copia, si está sana |
| `Despliegue/Apagar-BlueGreen.ps1` | Apaga el enrutador, azul y verde |

```powershell
docker build -t ecommerce-grpc/pagos:v1 PaymentService.gRPC
.\Despliegue\Desplegar-BlueGreen.ps1 -Imagen ecommerce-grpc/pagos:v1
```

Puertos: enrutador 5004 (HTTP) y 7004 (gRPC) · azul 5014 · verde 5024.

---

Elaborado por Jairo Alberto Zúñiga Gómez © 2026

## Clase 6 · Observabilidad: trazas, métricas, alarmas y tablero

```powershell
cd Infrastructure
docker compose up -d --build
```

| Dónde | Qué se ve |
|---|---|
| http://localhost:16686 | **Jaeger**: cada solicitud como una cascada de spans, servicio por servicio (el papel de AWS X-Ray) |
| http://localhost:5000/tablero | **Tablero**: cinco métricas de CloudWatch (LocalStack) y el estado de las dos alarmas |

| Archivo | Qué hace |
|---|---|
| `*/Observabilidad/Telemetria.cs` | OpenTelemetry en cada servicio: spans de entrada y de salida, enviados a Jaeger por OTLP |
| `OrderService.gRPC/Observabilidad/PropagacionTraza.cs` y `Mensajeria/PublicadorPedidos.cs` | Copia el `traceparent` en los atributos del mensaje SNS y lo lee al consumir: la traza cruza la cola |
| `*/Observabilidad/MetricasCloudWatch.cs` | Acumula contadores y latencias y cada 10 s los publica con `PutMetricData` (P50, P95 y P99 incluidos) |
| `ApiGateway.BFF/Observabilidad/` | Mide la latencia de los pedidos y sirve el tablero (`/tablero` y `/tablero/datos`) |
| `Infrastructure/cloudformation/observabilidad.yml` | Observabilidad como código: tema SNS de alarmas, alarma reactiva, alarma predictiva y dashboard |
| `Medir-Latencia.ps1` | 100 validaciones de un pedido de 5 líneas: P50, P95, P99 e histograma |
| `Generar-Carga.ps1` | Crea pedidos durante un rato; con `-TasaRechazo` Pagos rechaza una parte de los cobros |

Dos interruptores, que se fijan antes de `docker compose up -d` (en la carpeta `Infrastructure`):

```powershell
$env:PROPAGAR = "false"   # la traza no se copia en los mensajes (por defecto, sí)
$env:PARALELO = "true"    # Pedidos consulta las líneas en paralelo (por defecto, una tras otra)
docker compose up -d
```

Para volver a los valores por defecto: `Remove-Item Env:PROPAGAR, Env:PARALELO` y otra vez `docker compose up -d`.

**Después de recrear Pedidos, reinicie Pagos y Productos** antes de generar carga: `docker restart c6-payment-grpc c6-product-grpc`. Pedidos numera en memoria y vuelve a empezar en 1001; Pagos recuerda los cobros de esos números y no los rechaza (la carrera de alarmas no suena), y Productos toma las reservas como mensajes repetidos.

`Ver-Trazas.py` (Python 3, sin paquetes extra) lista en la terminal las trazas de Jaeger de los últimos segundos: `python Ver-Trazas.py 60 --pedido` (cuántas trazas y spans tiene cada pedido) o `--barras` (la cascada en texto).

## Despliegue de Pagos (Tarea 2)

### Integrantes (Grupo 1)

- Allan Arce
- Roger Benavides
- Fabio Ávila
- Rigoberto

### Jobs del pipeline `pagos` y Blue-Green

```mermaid
flowchart LR
    A[compilar-y-probar] --> B[imagen<br/>ghcr.io/favilap/pagos-grpc:&lt;commit&gt; y :latest]
    B --> C[smoke-test<br/>/health y /version de la imagen publicada]
    C --> D[desplegar<br/>estable en azul · nueva en verde · promover a :estable]
    A -. falla .-> E[alerta<br/>abre un issue]
    B -. falla .-> E
    C -. falla .-> E
    D -. falla / rollback .-> E
```

```mermaid
flowchart LR
    Cliente -->|5004 HTTP · 7004 gRPC| R[enrutador nginx<br/>activo.conf]
    R -->|tráfico activo| AZ[c5-pagos-azul :5014<br/>versión estable]
    R -. después del cambio .-> VE[c5-pagos-verde :5024<br/>versión nueva]
```

Dentro del job `desplegar`:

1. `docker pull <imagen>:estable`. Si existe, se despliega en **azul** con `Desplegar-BlueGreen.ps1 -Version estable`; si no, es el primer despliegue.
2. Blue-Green de `<imagen>:<commit>` en la copia inactiva (**verde**): salud, smoke test directo, cambio del tráfico, smoke test por el enrutador y ventana de métricas (40 solicitudes, umbral 5 % de errores). Si se pasa del umbral: **ROLLBACK AUTOMÁTICO** al color anterior y el job termina en rojo.
3. Solo si el paso 2 salió bien: `docker tag <imagen>:<commit> <imagen>:estable` y `docker push`.

### Etiquetas de la imagen

| Etiqueta | Qué significa |
|---|---|
| `<commit>` (7 caracteres) | La versión exacta de un commit. Es inmutable y es **la que se despliega**. |
| `latest` | La última imagen publicada, haya pasado o no el despliegue. No se despliega. |
| `estable` | La última versión que pasó el Blue-Green completo. Solo se mueve después de un despliegue exitoso; es la que se levanta como «versión anterior» en la siguiente ejecución. |

### Revertir a mano en una máquina

Si azul y verde siguen encendidos (por ejemplo, después de `.\Despliegue\Desplegar-BlueGreen.ps1 -Imagen ...`):

```powershell
.\Despliegue\Revertir.ps1          # devuelve el tráfico a la otra copia, solo si su /health responde 200
.\Despliegue\Apagar-BlueGreen.ps1  # apaga enrutador, azul y verde
```

Es instantáneo porque la versión anterior nunca se apagó: solo cambia `activo.conf` y se hace `nginx -s reload`.

### Evidencias

| # | Ejecución | Qué se ve |
|---|---|---|
| E1 | [ejecución 47966014034](https://github.com/Favilap/micro2-a3-github-actions/actions/runs/47966014034) | Push: PRIMER DESPLIEGUE OK · Versión estable: … |
| E2 | [ejecución 47966329905](https://github.com/Favilap/micro2-a3-github-actions/actions/runs/47966329905) | Run workflow sin opciones: estable en azul y DESPLIEGUE OK · activo = verde (…) |
| E3 | [ejecución 47966702984](https://github.com/Favilap/micro2-a3-github-actions/actions/runs/47966702984) | `tasa_fallas = 0.4`: ROLLBACK AUTOMÁTICO · desplegar ✗ · promover omitido · issue nuevo |
| E4 | [ejecución 47966723713](https://github.com/Favilap/micro2-a3-github-actions/actions/runs/47966723713) | `salud_rota`: smoke-test ✗ · desplegar no corre · issue nuevo |

### Probar-Trafico.ps1 durante el cambio (práctica, parte A, paso 5)

Tráfico continuo por el enrutador mientras se despliega v2 sobre v1 (azul → verde), en la máquina de Fabio:

```text
PS> .\Despliegue\Desplegar-BlueGreen.ps1 -Imagen ecommerce-grpc/pagos:v1
PS> .\Despliegue\Probar-Trafico.ps1 -Segundos 40     # en otra terminal, mientras corre el despliegue de v2
Tráfico hacia http://localhost:5004/version durante 40 s (Ctrl+C para cortar)
   0,4 s · #1    responde azul v1
  13,6 s · #93   responde verde v2
Solicitudes: 307 · fallidas: 0 · azul v1: 92 · verde v2: 215
```

`Desplegar-BlueGreen.ps1 -Imagen ecommerce-grpc/pagos:v2` terminó con `RESULTADO: DESPLIEGUE OK · activo = verde (v2)` (salud 200 en 3 s, smoke test directo y por el enrutador = v2, 0 errores en 40 solicitudes).

### ¿Qué haría AWS ECS?

En ECS, el **enrutador** nginx lo reemplaza un **Application Load Balancer** con dos *target groups* (azul y verde) y un listener de producción; el despliegue Blue-Green lo maneja ECS (estrategia blue/green nativa o CodeDeploy). El **smoke test directo** se hace contra el **listener de prueba** del ALB, con los *lifecycle hooks* (funciones Lambda que validan la versión nueva antes de mover el tráfico de producción). La **ventana de métricas** son las **alarmas de CloudWatch** (por ejemplo, 5XX del target group) vigiladas durante el *bake time*. El **rollback** es el **rollback automático** de ECS/CodeDeploy cuando una alarma se dispara o falla un hook, junto con el *deployment circuit breaker*, que devuelve el tráfico al target group anterior.
