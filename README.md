# diego_site
## 1. construcao de testos e paragrafos com HTML


## A. criacao de paragrafos ou frases 

#### Exemplo:

```html
<p id ="p1" onclick ="mudar_cor()">Aqui vai qualquer texto ou frase que queira</p>

```
### B. adicionando CSS aos paragrafos

#### Exemplo adicionando cores:

```css
#p1{

    color: blue;
}
```
### C. adicionando JavaScript aos paragrafos

#### Exemplo mudando cores:
```js
funcion mudar_cor(){

document.getElementById("p1").style.color = "brown";

}
```
### Observe que o mesmo p1 esta sendo repetido no HTML, CSS e JavaScript!!!

<br>

## 2. construcao de titulos e subtitulos



### A. toda pagina possui um unico tema. Para isso, use h1.
```html
<h1 id ="h1" onclick ="mudar_h1()">Tema da minha página</h1> 

<br>
```
### B. Adicionando CSS oa tema 


### exemplo adicinando um tipo de capitalizacao:
```css
# h1{

text-transform: lowercase;

}
```
<br>

### C. Adicinando JavaScript ao tema 

### Exemplo mudandando a capitalizacao padrao do CSS:
```js
function mudar_h1(){

document.getElementById("h1").style.texttransform = "uppercase";

}
```
### D. Toda pagina pode ter subtitulos para cada pedaço de conteudo, assim como um mercado possui um nome para cada corredor. Para isso, use h2.
```html
<h2 id ="h2" onclick ="mudar_h2()">Subtitulo da seçao frutas</h2>

<h2 id ="h2" onclick ="muadar_h_2()">Subtitulo da seçao de frios<h2>

<br>
```
### E. Adicionando CSS oas subtitulos 

#### Exemplos adicionando cor de fundo e alterando alinhamento:

```css
#h2{

background-color: cyan;

}

#h_2{

text-align: right;

}
```
<br>

### F. Adicionando JavaScript oa subtitulos 

#### Exemplo mudandando a cor de fundo e o alinhamento padrao do CSS.
```js
function mudar_h2(){

document.getElementById("h2").style.backgroundColor = "yellow";

}
```
```js
function mudar_h_2(){

document.getElementById("h_2").style.textAlign = "left";

}
```
<br>

## 3. construção listas ordenadas e deserdonadas

<br>

### A) listas ordenadas: agrupar itens que possuem uma relação de ordem crescente ou decrescente entre si.

### Exemplo 
```html
<h1>seleçoes nacionais mais vencedoras da Copa do Mundo FIFA:</h1>

<ol id ="ol1" onclick> ="mudar_ol1()>
<li>Brasil - 5</li>
<li>Alemanha - 4</li>
<li>Italia - 4</li>
<li>Argentina - 3</li>
<li>Uruguai - 2</li>
<li>França - 2</li>
<li>Espanha - 2</li>
<li>Inglaterra - 1</li>
</ol>

<br>
```
### B) customizando com CSS


#### exemplo alterando o tipo de ordenamento e sua cor:
```css
# ol1{

list-style-type: lower alpha; 

}

# ol1 > li:: marker{

color: red;

}
```
<br>

### C) Adicionando interação com o JS.

#### Exemplo modificando o tipo de ordenamendo:
```js
function mudar_ol1(){

document.getElementById("ol1").style.listStyleType = "decimal";

}
```
<br>

### D) Listas não ordenadas: agrupar itens que não possuem uma relação de ordem crescente ou decrescente entre si.


### Exemplo 
```html
<h1>os assuntos mais comuns em Estatiticas</h1>  

<ul id ="ul1" onclick ="mudar_ul1()">
<li>media</li>
<li>moda</li>
<li>mediana</li>
<li>variancia</li>
<li>amostragem</li>
<li>desvio padrao</li>
<li>intervalo de confiança</li>
</ul>

<br>
```
### E) Customizando com o CSS

#### Exemplo alterando o simbolo de destaque ao lado do nome e sua cor:
```css
# ul1{

list-styel-type: square;

}

# ul1 > li::marker{

color: coral;

}
```
<br>

### F) Adicionando interação com JS.

#### Exemplo modificando o simbolo de destaque 
```js
function mudar_ul1(){

document.getElementByid("ul1").style.listStyleType = "circle";

}
```
<br>

## 4. Imagens 

<br>

### A) imagens por padrao em site:


#### Exemplo:
```html
<figure>


<img id ="gifo"> onmouseenter ="mudar_gifo()" src=" ./imagens/html-css-js-gif" alt="GIF com a diferença entre HTML, CSS e JavaScript" witdch="480" height="480">

</figure>
```
<br>


### B) Customizando com o CSS

#### Exemplo adicionando arredondamento da borda, opacidade, borrão, brilho e sombreado de uma imagem:

<br>

```css
#gifo{

border-radius: 30px;
opacity: 0.8;
filter: blur(2px) brightness(150%) drop-shadow(10px 10px 1px red);

}
```
<br>

### C) Adicionando interação com o JS.

#### Exemplo modificando a imagem:
```js
function mudar_gifo(){


document.getElementById("gifo").style.borderRadius = "15px";
document.getElementById("gifo").style.opactiy = "0.7";
document.getElementById("gifo").style.filter = "blur(3px)";
document.getElementById("gifo").style.filter = "brightness(70%)";
document.getElementById("gifo").style.filter = "drop-shadow(6px 7px 2px coral)";

}
```
<br>

### 5. Videos 

<br>

### A) Videos por padrão em um site 

#### Exemplo:

```html

<video id="video_0" width ="640" height="360" controls>

<source src="./videos/movie1.mp4" type="video/mp4">

</video>
```
<br>

### B) videos vindo do Youtube com iframe

#### Exemplo:
```html

<iframe width="640" height="360" src="https://www.youtube.com/embed/LXb3EkWsInQ"title="COSTA RICA IN 4K 60fps HDR (ULTRA HD)"allow fullscreen></iframe>
```
<br>

### C) Customizando com o CSS 

#### Exemplo adicionando arredondamento da borda e sombreado no video:
```css
<br>

#video_0{

border-radius: 10px;
filter: drop-shadow(2px 2px 5px gray);

}
```
 <br>

## 6. Hiperlinks

<br>

### A) Hiperlimks para outros sites 

#### Exemplo abrindo o link em outra aba do navegador:
```html
<nav>

<a id ="link_1" href ="https://www.google.com" target ="_blank>Google</a>

<nav>
```
#### Exemplo abrindo o link na mesma aba do navegador:

```html
<nav>

<a id="link_1" href ="https://www.youtube.com">Youtube</a>

</nav>
```
<br>

### C) Customizando com o CSS 

#### Exemplo com os 4 estados de um limk:
```css
<br>

/* a aparencia padrao do link */
#link_0:link {

color: magenta;
transition: font-size 2s;

}

/*segundos após o link ser clicado a aparencia do link é alterada*/
#link_0:visited {

color: none;

}

/* altera a aparencia quando o mouse passa por cima (hover) do link */
#link_0:hover {

color: hotpink;
font-size: 2em;
transformation: font-size 2s;

}

/*altera a cor no exato momento que o link é clicado com o mouse */
#link_0:active {

color: none;

}
```