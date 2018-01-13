## # **Concepto de Recursividad**

Los métodos para solucionar problemas recursivos tienen varios elementos en común. Cuando se hace una llamada a un método recursivo para resolver un problema, el método en realidad es capaz de resolver solo el (los) caso(s) más simple(s), o caso(s) base. Si se hace la llamada al método con un caso base, el método devuelve un resultado. Cuando se hace  la llamada al método con un problema más complejo, el método comúnmente divide el problema en dos piezas conceptuales; una pieza que el método sabe cómo resolver y otra que no lo sabe. Para que se cumpla la recursividad, esta última pieza debe ser similar al problema original.

# **Paso recursivo**

Incluye una instrucción return, ya que su resultado se combina con la parte del problema que el método supo cómo resolver, para formar un resultado que se pasará de vuelta al método original que hizo la llamada.

# **Para que la recursividad termine (momento dado) **

Cada vez que el método se llama así mismo con una versión más simple del problema original, la secuencia de problemas cada vez más pequeños debe converger en un caso dado. 

# **Llamada recursiva indirecta**

Un método recursivo puede llamar a otro método, que a su vez puede hacer una llamada de vuelta al método recursivo.
Ejemplo:
El método A llama al método B, que hace una llamada devuelta al método A.

**Bibliografía**

Dietel,Paul.J.Y Harvey.M.Deitel;Como programar en Java. Sétima edición; Pearson Educación, México (2008).