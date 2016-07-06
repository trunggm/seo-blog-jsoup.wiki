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
    
    content.prepend('<img src="'+src+'">');
    // them mot tieu de con vao bai viet
    // dung chuan cho small title
    content.prepend('<h2 style="font-weight: 300; font-family: \''+'Open Sans'+'\', sans-serif;">'+smallTitle+'</h2>');
    
    content.select('code').remove();
    content.select('a').unwrap();
    content.select('aside').remove();
    data['content'] = content.html();
   return data;
}
```




