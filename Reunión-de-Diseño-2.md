**Estructura del mesnsaje**

serial;tipoAlerta

tipo de alertas(1: puerta abierta
                2: 3 intento fallidos
                3: proximidad)
**URI's**

unidadResidencial/hitorico/propietario/inmueble/

unidadResidencial/tipoAlerta/propietario/inmueble/

**historico:** si el dato que estamos obteniendo es solo historico (apertura de puerta) y no tiene relación con las alertas

**tipoAlerta:** si ya sabemos que no es un dato historico el tipo de alerta puede ser alta o media
  unidadResidencial/alta/propietario/inmueble/
  unidadResidencial/media/propietario/inmueble/

**Filtros**

Seguridad: unidadResidencial/alta/+ (permite a la seguridad ver todas las alertas altas en la unidad residencial en la cual estan)
Propietario: unidadResidencial/hitorico/propietario/+ (permite al propietario ver el comportamiento de sus inmuebles historico)
