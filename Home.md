# Blog SEO soup
## 1. Ham lay noi dung bai viet
* mot ham lay noi dung bai viet co dau vao la mot document html
* Tra ve la mot mang data gom 2 thanh phan la title cua bai viet
* va mot phan la noi dung cua bai viet
* duoi day la mot ham cu the de lay noi dung bai viet

mot ham co ban de lay noi dung bai post:

```
//Js function must return array of string link
function beforePost(document)
{
    var data = new Array();
    var title = document.select('title selector is here').text();
    data['title'] = title;

    // lay small title cua bai viet
    var smallTitleSelector = document.select('header.article__header > div > h1');
    var smallTitle = title;
    if(smallTitleSelector.size()>0){
        smallTitle = smallTitleSelector.text();
    }

    // de anh mac dinh cua bai viet
    // chung ta lay anh cover cua bai viet, co the co nhieu img trung selector vi vay chung ta se chuyen no
    // thanh mot array sau do moi xu ly
    var imgHeaderArray = document.select('span.article__imgWrapper > img').toArray();

    // neu ko co image cover thi chung ta se su dung mot image mac dinh cho bai viet
    // srcHeader = 'https://smhttp-nex.nexcesscdn.net/803313/static/images/blog/2016-02/button.jpg'
    // nen chon tu 8 den 10 img mac dinh sau do chon random
    var srcHeader = 'img mac dinh is here';
    if(imgHeaderArray.length>0){
        // neu bai viet co anh thi thay no bang anh cua bai viet 
        srcHeader = imgHeaderArray[0].attr('src');
    }

    // tiep thep chung ta chon phan contentWeb chinh cua web:
    var contentWeb = document.select('section.article__body');
    // xu ly cac thanh phan ko can thiet:
    contentWeb.select('div').remove();
    contentWeb.select('aside').remove();
    // loai bo cac the a
    contentWeb.select('a').unwrap();

    // de cac bai viet co cung mot form chung ta can lay tat ca cac doan text content
    // xu ly cac doan text va cho chung vao cac the da co san css
    // xu ly san o day:


    // tao mot the trong de chua content bai viet
    document.append('<div id="content-post"></div>')
    var content = document.select('#content-post');

    // them cover anh vs source srcHearder tu trc vao bai viet, co the kem them css
    content.prepend('<img src="'+srcHeader+'">');
    // them sumary smallTitle da lay o tren vao dau bai viet 
    content.prepend('<h2 style="font-weight: 300; font-family: \''+'Open Sans'+'\', sans-serif;">'+smallTitle+'</h2>');
    // chen noi dung vao cuoi bai
    content.append(contentWeb);
    data['content'] = content.html();
    return data;
}
```