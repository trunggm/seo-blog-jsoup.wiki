# Them mot anh va mot dong title tom tat vao bai viet, chinh sua bai viet

```


//Js function must return array of string link
function beforePost(document)
{
    var data = new Array();
    data['title'] = document.select('article header h1').text();
    
    // lay small title cua bai viet
    var smallTitle = '\t'+document.select('article section.deck h2').text();
    
    // de anh mac dinh cua bai viet
    var imgHeader = document.select('article figure img');
    var src ='https://smhttp-nex.nexcesscdn.net/803313/static/images/blog/2016-02/button.jpg'
    if(imgHeader.size()>0){
        // neu bai viet co anh thi thay no bang anh cua bai viet 
        src = imgHeader.attr('src');
    }
    
    var content = document.select('#drr-container');

    content.prepend('<img src="'+src+'">');
    // them mot tieu de con vao bai viet
    // dung chuan cho small title
    content.prepend('<h2 style="font-weight: 300; font-family: \''+'Open Sans'+'\', sans-serif;">'+smallTitle+'</h2>');
    
    // xoa bo cac thanh phan ko can thiet
    content.select('div').remove();
    content.select('a').unwrap();
    content.select('aside').remove();
    data['content'] = content.html();
   return data;
}
```




