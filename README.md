# Laboratorio AWS: Escalabilidad, Alta Disponibilidad y Observabilidad

## Objetivo

Implementar una arquitectura en AWS capaz de escalar automáticamente, mantener disponibilidad ante fallos y permitir la observación de métricas mediante CloudWatch.

---

# 8. Creación de Security Groups

Se crearon los grupos de seguridad necesarios para controlar el tráfico entre el Load Balancer y las instancias EC2.

---

# 9. Creación de instancia base

Se lanzó una instancia EC2 Amazon Linux configurada mediante User Data para instalar Apache y exponer una aplicación web simple junto con un endpoint `/health`.

---

# 10. Verificación de la instancia base

Se comprobó que la instancia estuviera en estado **Running** y que el endpoint principal y `/health` respondieran correctamente.

## Evidencia

![Instancia en ejecución](images/instanceRunning.png)

![Prueba de la instancia](images/instanceTest.png)

---

# 11. Creación de AMI

Se creó una Amazon Machine Image (AMI) a partir de la instancia base para reutilizar posteriormente la configuración en nuevas instancias.

---

# 12. Creación del Launch Template

Se creó un Launch Template utilizando la AMI generada previamente para automatizar el lanzamiento de nuevas instancias.

## Evidencia

![Launch Template creado](images/launchTemplateCreated.png)

---

# 13. Creación del Target Group

Se creó un Target Group configurado con health checks sobre la ruta `/health`.

## Evidencia

![Target Group creado](images/targetGroupCreated.png)

---

# 14. Creación del Application Load Balancer

Se creó un Application Load Balancer (ALB) para distribuir el tráfico entre las instancias registradas en el Target Group.

## Evidencia

![Load Balancer creado](images/loadBalancerCreated.png)

---

# 15. Creación del Auto Scaling Group

Se creó un Auto Scaling Group utilizando el Launch Template y asociándolo al Target Group del Load Balancer.

**Configuración utilizada:**

- Desired Capacity: 2
- Minimum Capacity: 2
- Maximum Capacity: 3
- Política de escalamiento basada en CPU

---

# 16. Verificación de instancias creadas automáticamente

Se verificó que el Auto Scaling Group lanzara automáticamente las instancias configuradas.

## Evidencia

![Instancias creadas por Auto Scaling](images/autoscalingInstancesCreated.png)

---

# 17. Verificación del Target Group

Se comprobó que las instancias registradas fueran marcadas como saludables (**Healthy**) por los health checks.

## Evidencia

![Health checks exitosos](images/healthycheck.png)

---

# 18. Prueba del Load Balancer

Se accedió al DNS público del Load Balancer para verificar la distribución del tráfico entre distintas instancias.

## Evidencia

![Prueba del Load Balancer](images/LoadBalancerTest.png)

---

# 19. Actividad 1: Análisis de escalabilidad y alta disponibilidad

### ¿Qué componente distribuye el tráfico?

El **Application Load Balancer (ALB)** distribuye las solicitudes entrantes entre las instancias disponibles.

### ¿Qué componente decide cuántas instancias deben existir?

El **Auto Scaling Group (ASG)** administra automáticamente la cantidad de instancias de acuerdo con las políticas configuradas.

### ¿Qué componente verifica la salud de las instancias?

El **Target Group**, mediante los **Health Checks**, verifica periódicamente el estado de las instancias.

### ¿Por qué se seleccionan dos zonas de disponibilidad?

Porque permiten tolerar fallos de infraestructura en una zona y mantener el servicio disponible desde la otra.

### ¿Qué diferencia existe entre Target Group y Auto Scaling Group?

- El **Target Group** administra los destinos que reciben tráfico y verifica su estado.
- El **Auto Scaling Group** administra la creación y eliminación automática de instancias.

### ¿Qué pasaría si una instancia falla?

El Target Group la marcaría como no saludable y el Load Balancer dejaría de enviarle tráfico.

### ¿Qué pasaría si aumenta la carga?

El Auto Scaling Group puede crear nuevas instancias para atender la demanda y mantener el rendimiento esperado.

---

# 20. Generación de carga

Se generó carga sobre el sistema para provocar un aumento en la utilización de recursos y validar el comportamiento de escalamiento automático.

---

# 21. Observación del escalamiento

Se monitoreó el Auto Scaling Group durante la prueba para verificar el incremento de la capacidad deseada.

## Evidencia

![Capacidad aumentada](images/desiredCapacityAumented.png)

---

# 22. Actividad 2: Análisis del escalamiento

### ¿Qué métrica activó la política de escalamiento?

La métrica **CPUUtilization**.

### ¿Cuántas instancias había antes de la prueba?

**2 instancias.**

### ¿Cuántas instancias hubo después?

**3 instancias.**

### ¿Cuánto tiempo tardó el sistema en reaccionar?

**TODO: indicar tiempo observado.**

### ¿Qué limitación tiene usar solo CPU como métrica de escalamiento?

Puede no representar adecuadamente la carga real de una aplicación. Una aplicación podría tener muchas solicitudes activas sin consumir demasiada CPU.

### ¿Qué otra métrica podría ser útil para una aplicación web?

- RequestCount
- RequestCountPerTarget
- TargetResponseTime
- NetworkIn/NetworkOut

---

# 23. Métricas del Load Balancer

Se revisaron métricas publicadas por CloudWatch para analizar el comportamiento del balanceador bajo carga.

## Evidencia

![Request Count](images/cloudwatchRequestCount.png)

![Target Response Time](images/cloudwatchTargetResponseTime.png)

---

# 24. Métricas del Auto Scaling Group

Se observaron métricas del grupo, incluyendo capacidad deseada y cantidad de instancias activas.

---

# 25. Métricas de EC2

Se analizaron métricas de las instancias EC2 como utilización de CPU y estado general.

---

# 26. Actividad 3: Análisis de observabilidad

## Métrica 1: CPUUtilization

- **Servicio AWS:** EC2
- **Valor antes de la carga:** TODO
- **Valor durante la carga:** TODO
- **Valor después de la carga:** TODO
- **Interpretación:** La CPU aumentó durante la generación de carga y posteriormente disminuyó al finalizar la prueba.
- **Decisión arquitectónica:** Permite activar políticas de Auto Scaling.

## Métrica 2: RequestCount

- **Servicio AWS:** Application Load Balancer
- **Valor antes de la carga:** TODO
- **Valor durante la carga:** TODO
- **Valor después de la carga:** TODO
- **Interpretación:** Refleja el volumen de tráfico recibido por la aplicación.
- **Decisión arquitectónica:** Permite dimensionar la infraestructura según la demanda real.

## Métrica 3: TargetResponseTime

- **Servicio AWS:** Application Load Balancer
- **Valor antes de la carga:** TODO
- **Valor durante la carga:** TODO
- **Valor después de la carga:** TODO
- **Interpretación:** Mide el tiempo que tardan las instancias en responder.
- **Decisión arquitectónica:** Ayuda a identificar cuellos de botella y necesidades de escalamiento.

---

# 27. Simulación de falla

Se detuvo manualmente una instancia perteneciente al Auto Scaling Group para validar la capacidad de recuperación del sistema.

## Evidencia

!ASG después de detener instancia

images/TargetGroupWhenStoppedInstance.png

---

# 28. Validación de continuidad del servicio

Se verificó que el Load Balancer continuara respondiendo correctamente mientras el Auto Scaling Group reemplazaba la instancia afectada.

---

# 29. Actividad 4: Análisis de alta disponibilidad

### ¿Qué ocurrió cuando se detuvo una instancia?

La instancia dejó de responder y fue marcada como no saludable.

### ¿El Load Balancer siguió respondiendo?

Sí, continuó enviando tráfico a las instancias saludables.

### ¿El Target Group detectó la falla?

Sí, mediante los health checks configurados.

### ¿El Auto Scaling Group lanzó una nueva instancia?

Sí, recuperó automáticamente la capacidad deseada del grupo.

### ¿Qué diferencia existe entre ocultar una falla y recuperarse de una falla?

- **Ocultar una falla:** el usuario no percibe la interrupción porque existen recursos alternativos atendiendo las solicitudes.
- **Recuperarse de una falla:** el sistema reemplaza automáticamente el recurso afectado para volver al estado deseado.

### ¿Qué atributo de calidad se evidencia en esta prueba?

La **alta disponibilidad** y la **tolerancia a fallos**.

---

# Conclusiones

- El Auto Scaling Group permitió ajustar automáticamente la capacidad de la aplicación según la demanda.
- El Application Load Balancer distribuyó correctamente las solicitudes entre múltiples instancias.
- Los Health Checks detectaron fallos de manera automática.
- CloudWatch proporcionó visibilidad sobre el estado y comportamiento de la arquitectura.
- La integración entre ALB, Target Groups y Auto Scaling permitió implementar una solución escalable, observable y altamente disponible en AWS.
