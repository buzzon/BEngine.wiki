# BEngine - Главный класс движка
## включает в себя
### public:
`BEngine();` - инициализирует GLFW версии 3.3 <br>
`ShaderProgram shaderProgram;` - link Шейдерную программу  <br>
`Window window;` - link Главное окно  <br>
`void UsingGlew();` - Метод активации Glew <br>
`void WriteSpecifications();` - Метод выводит в консоль доступных характеристики ПК <br>
`void CalculateNewDeltaTime();` - Вычисляет новое значение deltaTime <br>
### private:
`int GetMaxNR();` - Максимальное количество входных переменных-вершин, передаваемых в шейдер<br>
`GLfloat deltaTime;` - Время, прошедшее между последним и текущим кадром <br>
`GLfloat lastFrame;` - Время вывода последнего кадра <br>


