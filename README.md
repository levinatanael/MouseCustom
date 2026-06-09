# 🖱️ MouseCustom

Biblioteca utilitária para controle programático do mouse no Windows, construída em C# para aplicações **Windows Forms** com suporte a cliques, posicionamento e feedback visual via cursor.

---

## 📦 Namespace

```csharp
using Mouse.Levi.Utils;
```

---

## ✅ Requisitos

- .NET Framework 4.0+ (ou .NET compatível com `System.Windows.Forms`)
- Windows (depende de `user32.dll` via P/Invoke)

---

## 🚀 Como usar

Adicione a DLL como referência ao seu projeto e importe o namespace:

```csharp
using Mouse.Levi.Utils;
```

Todos os membros são `static` — nenhuma instância necessária.

---

## 📐 Posicionamento

### Propriedades

| Propriedade | Tipo | Descrição |
|---|---|---|
| `MouseCustom.PositionX` | `int` | Coordenada X atual do cursor |
| `MouseCustom.PositionY` | `int` | Coordenada Y atual do cursor |
| `MouseCustom.Position` | `Point` | Posição atual do cursor como `Point` |

### Métodos

```csharp
// Mover para coordenadas absolutas
MouseCustom.NewPosition(int x, int y);

// Mover usando Point
MouseCustom.NewPosition(Point position);
```

**Exemplo:**
```csharp
MouseCustom.NewPosition(500, 300);
Console.WriteLine(MouseCustom.PositionX); // 500
```

---

## 🖱️ Cliques

Todos os métodos de clique possuem sobrecargas para facilitar o uso em diferentes cenários.

---

### Clique Esquerdo

```csharp
// Clique simples na posição atual
MouseCustom.ClickLeft();

// Clique com delay (em segundos) — exibe ícone de loading durante a espera
MouseCustom.ClickLeft(int secondsDelayBeforeClick);

// Move para a posição e clica
MouseCustom.ClickLeft(int positionX, int positionY);
MouseCustom.ClickLeft(Point position);

// Move para a posição, aguarda e clica
MouseCustom.ClickLeft(int secondsDelayBeforeClick, int positionX, int positionY);
MouseCustom.ClickLeft(int secondsDelayBeforeClick, Point position);
```

---

### Clique Direito

```csharp
// Clique simples na posição atual
MouseCustom.ClickRight();

// Clique com delay (em segundos) — exibe ícone de loading durante a espera
MouseCustom.ClickRight(int secondsDelayBeforeClick);

// Move para a posição e clica
MouseCustom.ClickRight(int positionX, int positionY);
MouseCustom.ClickRight(Point position);

// Move para a posição, aguarda e clica
MouseCustom.ClickRight(int secondsDelayBeforeClick, int positionX, int positionY);
MouseCustom.ClickRight(int secondsDelayBeforeClick, Point position);
```

---

### Exemplos práticos

```csharp
// Clicar na posição atual imediatamente
MouseCustom.ClickLeft();

// Mover para (200, 400) e clicar com botão direito
MouseCustom.ClickRight(200, 400);

// Mover para um Point e clicar com botão esquerdo após 2 segundos
var target = new Point(800, 600);
MouseCustom.ClickLeft(2, target);

// Clicar com delay sem mover o mouse
MouseCustom.ClickLeft(3);
```

> ⚠️ Métodos com `secondsDelayBeforeClick` bloqueiam a thread com `Thread.Sleep`. Para uso em UI, considere chamá-los em uma `Task` separada.

---

## ⏳ Cursor / Ícone

| Método | Descrição |
|---|---|
| `MouseCustom.SetLoadingIcon()` | Exibe o cursor de carregamento (`WaitCursor`) |
| `MouseCustom.SetDefaultIcon()` | Restaura o cursor padrão (`Default`) |

> Os métodos de clique com delay já chamam `SetLoadingIcon` e `SetDefaultIcon` automaticamente.

**Uso manual:**
```csharp
MouseCustom.SetLoadingIcon();
// operação demorada...
MouseCustom.SetDefaultIcon();
```

---

## 📋 Referência completa

| Método | Descrição |
|---|---|
| `ClickLeft()` | Clique esquerdo na posição atual |
| `ClickLeft(delay)` | Clique esquerdo com delay em segundos |
| `ClickLeft(x, y)` | Move e clica com botão esquerdo |
| `ClickLeft(point)` | Move para Point e clica com botão esquerdo |
| `ClickLeft(delay, x, y)` | Move, aguarda e clica com botão esquerdo |
| `ClickLeft(delay, point)` | Move para Point, aguarda e clica com botão esquerdo |
| `ClickRight()` | Clique direito na posição atual |
| `ClickRight(delay)` | Clique direito com delay em segundos |
| `ClickRight(x, y)` | Move e clica com botão direito |
| `ClickRight(point)` | Move para Point e clica com botão direito |
| `ClickRight(delay, x, y)` | Move, aguarda e clica com botão direito |
| `ClickRight(delay, point)` | Move para Point, aguarda e clica com botão direito |
| `NewPosition(x, y)` | Move o cursor para as coordenadas informadas |
| `NewPosition(point)` | Move o cursor para o Point informado |
| `SetLoadingIcon()` | Exibe cursor de carregamento |
| `SetDefaultIcon()` | Restaura cursor padrão |

---

## 🔧 Detalhes técnicos

Internamente, a biblioteca utiliza a função `mouse_event` da `user32.dll` via **P/Invoke** para simular os eventos de mouse no nível do sistema operacional.

```csharp
[DllImport("user32.dll", CharSet = CharSet.Auto, CallingConvention = CallingConvention.StdCall)]
private static extern void mouse_event(int dwFlags, int dx, int dy, int cButtons, int dwExtraInfo);
```

| Flag | Valor | Evento |
|---|---|---|
| `MOUSEEVENTF_LEFTDOWN` | `0x0002` | Pressionar botão esquerdo |
| `MOUSEEVENTF_LEFTUP` | `0x0004` | Soltar botão esquerdo |
| `MOUSEEVENTF_RIGHTDOWN` | `0x0008` | Pressionar botão direito |
| `MOUSEEVENTF_RIGHTUP` | `0x0010` | Soltar botão direito |

---

## 👤 Autor

**Levi Natanael** — [github.com/levinatanael](https://github.com/levinatanael)
