#  Herencia y Polimorfismo en Python

## Introducción

La programación orientada a objetos (POO) en Python es una metodología que permite estructurar un programa en fragmentos reutilizables llamados "objetos". Estos objetos pueden representar entidades del mundo real y tener características (atributos) y comportamientos (métodos). La herencia y el polimorfismo son dos pilares fundamentales en POO que facilitan la creación de código modular, escalable y mantenible.

---

## Herencia

### Definición

La **herencia** es un mecanismo que permite que una nueva clase derive (herede) propiedades y comportamientos de una clase existente. Esto facilita la reutilización del código y permite que nuevas funcionalidades se añadan con un mínimo de código repetido. La clase de la que se hereda se denomina *superclase* o *clase base*, y la clase que hereda se denomina *subclase* o *clase derivada*.
Las clases derivadas pueden redefinir métodos de su clase base. Como los métodos no tienen privilegios especiales cuando llaman a otros métodos del mismo objeto, un método de la clase base que llame a otro método definido en la misma clase base puede terminar llamando a un método de la clase derivada que lo haya redefinido.
<img width="582" alt="Captura de pantalla 2024-07-25 a la(s) 11 21 57 p  m" src="https://github.com/user-attachments/assets/a25a8047-6e9e-4a05-abfd-64e803f67d43">

<img width="349" alt="Captura de pantalla 2024-07-25 a la(s) 11 22 13 p  m" src="https://github.com/user-attachments/assets/9645d366-a57e-496b-bafb-ba05720e9c7b">


### Tipos de Herencia

En Python, existen varios tipos de herencia:

1. **Herencia Simple:** Una subclase hereda de una única superclase.
2. **Herencia Múltiple:** Una subclase hereda de más de una superclase.
3. **Herencia Multinivel:** Una subclase hereda de otra subclase, formando una jerarquía.




## Polimorfismo

### Definición


El **polimorfismo** es un principio en la programación orientada a objetos que permite a los objetos de diferentes clases ser tratados como objetos de una clase común. Esto se logra a través de métodos con el mismo nombre en diferentes clases, que se implementan de manera específica para cada clase. El polimorfismo permite que una función use objetos de varias formas, mejorando la flexibilidad y escalabilidad del código.

<img width="263" alt="Captura de pantalla 2024-07-25 a la(s) 11 16 53 p  m" src="https://github.com/user-attachments/assets/0a27a67e-17ef-4202-b43d-dd61ec6f434c">
<img width="278" alt="Captura de pantalla 2024-07-25 a la(s) 11 17 38 p  m" src="https://github.com/user-attachments/assets/3e7aefd6-d2a6-4b1e-a74f-732769bdc041">
<img width="300" alt="Captura de pantalla 2024-07-25 a la(s) 11 17 47 p  m" src="https://github.com/user-attachments/assets/dbf97238-e73d-4fee-9813-cbf1085d5011">

