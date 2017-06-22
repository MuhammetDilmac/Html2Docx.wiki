# Paragraph Properties
## Supporting Paragraph Style Properties
* text-align (justify, center, left, right); 
```html
<p style="text-align: center;">Html2Docx</p>
```
* text-indent (px);
```html
<p style="text-indent: 15px;">Html2Docx</p>
```
* background-color (Hex Color);
```html
<p style="background-color: #ffffff;">Html2Docx</p>
```
* line-height (Number);
```html
<p style="line-height: 2;">Html2Docx</p>
```
* Multiple usage supporting;
```html
<p style="text-align: center; line-height: 2; background-color: #0000ff">Text</p>
```

## Supporting Inline Paragraph Tags
* Strong;
```html
<p>Html<strong>2</strong>Docx</p>
```
* Italic
```html
<p>Html<i>2</i>Docx</p>
```
* Underline;
```html
<p>Html<u>2</u>Docx</p>
```
* Font Color;
```html
<p>Html<font color="#00ff00">2</font>Docx</p>
```
* Stroke;
```html
<p>Html<s>2</s>Docx</p>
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
  <p style="text-align: right;"><strong>Lorem</strong> <i>Ipsum</i>, <u>dizgi</u> <s>ve</s> <font color="#ff0000">baskı</font> endüstrisinde kullanılan mıgır metinlerdir.</p>
  <p style="text-align: justify;">Lorem Ipsum, adı bilinmeyen bir matbaacının bir hurufat numune kitabı oluşturmak üzere bir yazı galerisini alarak karıştırdığı 1500'lerden beri endüstri standardı sahte metinler olarak kullanılmıştır.</p>
  <p style="background-color: #00ff00;">Beşyüz yıl boyunca varlığını sürdürmekle kalmamış, aynı zamanda pek değişmeden elektronik dizgiye de sıçramıştır.</p>
  <p style="text-indent: 5px;">1960'larda Lorem Ipsum pasajları da içeren Letraset yapraklarının yayınlanması ile ve yakın zamanda Aldus PageMaker gibi Lorem Ipsum sürümleri içeren masaüstü yayıncılık yazılımları ile popüler olmuştur.</p>
  <p style="text-indent: 30px;">Yaygın inancın tersine, Lorem Ipsum rastgele sözcüklerden oluşmaz.</p>
  <p style="text-align: center; line-height: 2; background-color: #0000ff">Kökleri M.Ö. 45 tarihinden bu yana klasik Latin edebiyatına kadar uzanan 2000 yıllık bir geçmişi vardır. </p>
</body>
</html>
HTML

Html2Docx.render(options)
```

Output;
![Paragraph Output](https://pbs.twimg.com/media/DC2qiy_XUAAmFGL.jpg:large)

