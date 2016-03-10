![Icono irentals](https://github.com/LPC-RoR/maqApp/blob/master/irental.gif)

##Sólo el usuario _administrador de la empresa_ tiene acceso al perfil de la empresa!

Se accede a través del un boton en el menú principal que aparece sólo para el _administrador del sistema_.
![Boton Perfil Empresa](https://github.com/LPC-RoR/maqApp/blob/master/boton-perfil-empresa.gif)

![Perfil Empresa](https://github.com/LPC-RoR/maqApp/blob/master/perfil-empresa.gif)

Revisaremos el formulario de arriba a abajo e izquierda a derecha:

1. **icono de la empresa** : el formulario provee las facilidades para subir el _logo de la empresa_. Este logo se utilizará para distinguir sesiones de la empresa y para diferenciar acciones en la gestión de _avisos_ y _pedidos_.
1. **rut/id** : se debe ingresar un _id_ único, se puede usar el _rut de la empresa_ pero si este es el caso, debe ser cuidadoso pues el formulario no verifica el dígito verificador.
1. **consorcio** : a la derecha del campo _rut/id_ se encuentra un check box para definir cuando una empresa registrada es un _consorcio_. En la imagen anterior no se muestra pues _sólo se despliega si no se han ingresado máquinas a la empresa_. Si la empresa es un _consorcio_, el formulario despliega a su derecha una lista donde se pueden agregar las empresas que participan del consorcio.
1. **alias** : es un nombre corto de la empresa, util para su inclusión en reportes y tablas muy pobladas.
1. **razon Social** : a la derecha del campo _alias_ es el nombre formal de la empresa.
1. **dirección, comuna, ciudad, teléfono** no requieren explicación
1. **nombre del administrador**, el nombre completo del administrador de la empresa.
1. **email del administrador**, aparece por defecto el email del usuario que creo la empresa, al cambiar este campo por otro email, se cambia el administrador de la empresa.
1. **contrato tipo** el formulario permite subir un _pdf_ que contenga el _Contrato de arriendo tipo_ utilizado por la empresa para formalizar sus arriendos. Esto le permitirá evaluar a los posibles clientes en detalle las condiciones exigidas por el propietario de las máquinas.

Los cambios realizados en el perfil se aplican inmediatamente a todas las sesiones activas.

| [www.irentals.cl](http://www.irentals.cl) | [wiki](https://github.com/LPC-Ltda/iRentals/wiki) | [Registrar nuevo usuario](https://github.com/LPC-Ltda/iRentals/wiki/Registrar-un-nuevo-usuario-de-empresa-existente) |