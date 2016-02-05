Base url: http://YOUR_DOMAIN/oto-app-api/?apikey=vV85LEH2cUJjshrFx5

## Avaible params
1. &startpage=1

2. &list-all-courses=1
	&parent=
3. &courses-slider=1

4. &list-taxonomy=1
5. &post_vote 
5.1 &new_vote

## Description of params
1. GET only, lists all startpage boxes and slider images. 
    * startpage Objects: 
    * id – The id 
    * title – The top title 
    * content – The image description
    * image_url – The image url
    * on_link – The link on image for redirects 
    * row – The id of the row that the obeject should be inserted on
    * postion – The postion on row
    * is_dyn – Zero( 0 ) for static, one( 1 ) uses dyn_link

1. GET only, lists all courses. Needs the id of master category. For ETER &parent=43 "list_all_courses" Objects: 
    * id – The id 
    * description – The category/course description 
    * content – The image description
    * image_url – The image url
    * on_link – The link on image for redirects 
    * row – The id of the row that the obeject should be inserted on
    * postion – The postion on row

1. GET only, lists all slides in the courses slider “courses_slider” Objects: 
    * id – The id 
    * title – The top title 
    * content – The image description
    * image_url – The image url
    * on_link – The link on image for redirects 
    * row – The id of the row that the obeject should be inserted on
    * postion – The position on row
