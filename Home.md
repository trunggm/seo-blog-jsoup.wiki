# Blog SEO soup
1. unwrap toan bo the a co trong noi dung bai post.

`
//Js function must return array of string link

// ham nay unwrap toan bo the a trong noi dung dc lay 

// ham nay lay noi dung dc crawl va chuyen no thanh noi dung post
// co 2 bien dc tra ve tuong ung voi 1 array:
// title: tieu de cua bai viet
// content: noi dung cua bai viet.
// xu ly ham nay gom xoa bo cac noi dung ko can thiet trong bai viet
// xoa bo toan bo cac the a ma van giu noi dung cua bai viet
function beforePost(document)
{
    var data = new Array();
    // lay tieu de cua bai viet 
    var title = document.select(\'div.main div h1\').text();
    data['title'] = title;
    
    // lay noi dung bai viet
    var content = document.select(\'article div div:nth-child(5)\');
    // unwrap a select element
    content.select('a').unwrap();
    //log(content);
    data['content'] = content.html();
   return data;
}                                                	
                                                	`