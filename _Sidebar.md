# Them mot anh va mot dong title tom tat vao bai viet, chinh sua bai viet

```
//Js function must return array of string link
function beforePost(document)
{
    var data = new Array();
    data['title'] = document.select('header h1').text();
    var imgHeader = document.select('section article figure img');
    var smallTitle = '\t'+document.select('section.deck h2').text();
    var attrs = imgHeader.html();
    var src = imgHeader.attr('src');
    var content = document.select('#drr-container');
    
    // them mot tieu de con vao bai viet
    content.prepend('<div style="color:#6E6A6B; font-size:22px; font-weight: 500;">'+smallTitle+'</div>')
    // them mot anh vao dau bai viet 
    content.prepend('<img src="'+src+'">');
    // xoa bo cac thanh phan thua
    content.select('code').remove();
    content.select('a').unwrap();
    content.select('aside').remove();
    data['content'] = content.html();
   return data;
}
```




