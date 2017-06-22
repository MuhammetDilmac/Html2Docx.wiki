# Heading Properties
## Supporting Heading Tags
* h1
* h2
* h3
* h4
* h5
* h6
* h7
* h8
* h9

## Supporting Heading Style Properties
* text-align (justify, center, left, right); 
```html
<h1 style="text-align: center;">Html2Docx</h1>
```
* text-indent (px);
```html
<h1 style="text-indent: 15px;">Html2Docx</h1>
```
* background-color (Hex Color);
```html
<h1 style="background-color: #ffffff;">Html2Docx</h1>
```
* line-height (Number);
```html
<h1 style="line-height: 2;">Html2Docx</h1>
```
* Multiple usage supporting;
```html
<h1 style="text-align: center; line-height: 2; background-color: #0000ff">Text</h1>
```

## Supporting Inline Paragraph Tags
* Strong;
```html
<h1>Html<strong>2</strong>Docx</h1>
```
* Italic
```html
<h1>Html<i>2</i>Docx</h1>
```
* Underline;
```html
<h1>Html<u>2</u>Docx</h1>
```
* Font Color;
```html
<h1>Html<font color="#00ff00">2</font>Docx</h1>
```
* Stroke;
```html
<h1>Html<s>2</s>Docx</h1>
```

Example;

```ruby
require 'Html2Docx'
options = {}
options[:output] = '/home/muhammet/Output.docx'
options[:html] = <<-HTML
<!DOCTYPE html>
<html>
<body>
  <h1 style="text-align: right;"><strong>Lorem</strong> <i>Ipsum</i>, <u>dizgi</u> <s>ve</s> <font color="#ff0000">baskı</font> endüstrisinde kullanılan mıgır metinlerdir.</h1>
  <h2 style="text-align: justify;">Lorem Ipsum, adı bilinmeyen bir matbaacının bir hurufat numune kitabı oluşturmak üzere bir yazı galerisini alarak karıştırdığı 1500'lerden beri endüstri standardı sahte metinler olarak kullanılmıştır.</h2>
  <h3 style="background-color: #00ff00;">Beşyüz yıl boyunca varlığını sürdürmekle kalmamış, aynı zamanda pek değişmeden elektronik dizgiye de sıçramıştır.</h3>
  <h4 style="text-indent: 5px;">1960'larda Lorem Ipsum pasajları da içeren Letraset yapraklarının yayınlanması ile ve yakın zamanda Aldus PageMaker gibi Lorem Ipsum sürümleri içeren masaüstü yayıncılık yazılımları ile popüler olmuştur.</h4>
  <h5 style="text-indent: 30px;">Yaygın inancın tersine, Lorem Ipsum rastgele sözcüklerden oluşmaz.</h5>
  <h6 style="text-align: center; line-height: 2; background-color: #0000ff">Kökleri M.Ö. 45 tarihinden bu yana klasik Latin edebiyatına kadar uzanan 2000 yıllık bir geçmişi vardır. </h6>
</body>
</html>
HTML

Html2Docx.render(options)
```

Output;
![Heading Output](https://pbs.twimg.com/media/DC7wK_AXcAIzA-2.jpg:large)
