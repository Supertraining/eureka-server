# Eureka Server

Registra `customer-service` y `product-service` en el entorno local. Customer Service usa el registro para resolver el nombre `product-service` desde Feign.

Con Java 21, iniciá Config Server y después ejecutá:

```powershell
./mvnw.cmd spring-boot:run
```

Abrí [el panel de Eureka](http://127.0.0.1:8761/) y, después de iniciar productos y clientes, verificá que aparezcan `PRODUCT-SERVICE` y `CUSTOMER-SERVICE`. El registro y la caché del cliente pueden tardar en reflejarse. Para verificar compilación y empaquetado, ejecutá `./mvnw.cmd clean verify`.
