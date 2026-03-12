# Repositorios remotos en GitHub

GitHub permite almacenar repositorios Git en la nube y colaborar con otros desarrolladores.

## Crear un repositorio en GitHub

Para crear un repositorio debemos:

1. Ir a https://github.com
2. Iniciar sesión con nuestra cuenta
3. Pulsar en **New repository**
4. Escribir el nombre del repositorio
5. Pulsar **Create repository**

## Conectar un repositorio local con GitHub

Una vez creado el repositorio en GitHub podemos conectarlo con nuestro proyecto local.

Primero añadimos el repositorio remoto:

```
git remote add origin https://github.com/usuario/repositorio.git
```

Después enviamos los archivos al repositorio:

```
git push -u origin main
```

## Clonar un repositorio

También podemos descargar un repositorio existente usando el comando:

```
git clone https://github.com/usuario/repositorio.git
```

Este comando descargará todos los archivos del repositorio en nuestro ordenador.

## Ventajas de usar GitHub

- Permite colaborar con otros desarrolladores
- Guarda copias del proyecto en la nube
- Facilita compartir código
- Permite revisar cambios mediante pull requests