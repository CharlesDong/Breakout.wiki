Like I said before, there's already a Breakout (2D game) tutorial on LearnOpenGL (https://learnopengl.com). So why I rewrite it? That's because the Breakout code on LearnOpenGL has lots of places to improve. Here are some places.

Sorry to Joey de Vries, the author of LearnOpenGL.

## 1. Naming

```c++
class Game
{
public:
        GameState  State;	
        GLboolean  Keys[1024];
        GLuint	   Width, Height;

        Game(GLuint width, GLuint height);
        ~Game();

        void Init();
        void ProcessInput(GLfloat dt);
        void Update(GLfloat dt);
        void Render();
};
```

The naming is not good. Usually a variable or function name will start with a lowercase letter, but here they all start with uppercase letter! Maybe you'll say that some people (e.g. Microsoft and GLM) uses this style, but what about this?

```c++
class Texture2D
{
public:
    GLuint ID;
    GLuint Width, Height;
    GLuint Internal_Format;
    GLuint Image_Format;
    GLuint Wrap_S;
    GLuint Wrap_T;
    GLuint Filter_Min;
    GLuint Filter_Max;
    
    Texture2D();
    void Generate(GLuint width, GLuint height, unsigned char* data);
    void Bind() const;
};
```

I'm sure variable names such as `Internal_Format`, `Image_Format` are not good at all.

## 2. Class member accessibility

Maybe you have found it out already, lots of class members have 'public' as their accessibility. Take the `Game` class for example:

```c++
class Game
{
public:
        GameState  State;	
        GLboolean  Keys[1024];
        GLuint	   Width, Height;

        Game(GLuint width, GLuint height);
        ~Game();

        void Init();

        void ProcessInput(GLfloat dt);
        void Update(GLfloat dt);
        void Render();
};
```

See? The class members `State`, `Keys`, `Width` and `Height` are 'public'. If you know a little about object-oriented programming (OOP) you'll know that class members should be 'private' and provide some methods to get these members, because class is used to encapsulate data! Set all members to 'public' is against the whole idea of OOP!

## 3. Passing extra arguments

I found that the Breakout code on LearnOpenGL passes extra arguments. Take `ParticleGenerator` for example:
```c++
class ParticleGenerator
{
public:
    ParticleGenerator(Shader shader, Texture2D texture, GLuint amount);
    ...
};
```