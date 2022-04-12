Welcome to the KinderCare wiki!
KinderCare  Wiki
 
INFO 3602 Project: KinderCare
 
Group Members:
Jewel Coker - 816014352
Jevon Greenridge - 816010441
Sade Audain - 816013000
 

Project Overview
As a result of the COVID-19 pandemic, many schools and early care facilities closed quickly in 2020, forcing instructors and students to adapt to online learning, which was difficult for them. Children struggled to grasp the concept of online learning, and parents were unprepared to assist them, resulting in a decline in children's learning capacities and dissatisfaction with distance learning. Our team decided to make a website for kids, specifically for Grade K. Creating a children's website will fill in the gaps in terms of information quality, interactive activities, and worksheets that parents can use to help their children develop their motor abilities.  KinderCare is a user-friendly website dedicated to providing modern schooling to young children not quite focused enough for online learning. Parents are greeted by a navigation menu with options such as Home, Education, Activities, Products, and About Us when they arrive at KinderCare.
 
Project Team Description
The following individuals contribute toward the development and implantation of the project. Also, roles were interchangeable throughout the project.
Their names are as followed:
Jewel Coker – Project Lead - jewel.coker@my.uwi.edu
Jevon Greenridge - Development Lead - jevon.greenridge@my.uwi.edu
Sade Audain – Documenter Lead- sade.audain@my.uwi.edu
 
 
 
Website Goals
Our goal was to create a website for children around the world that provides information on activities and education programs that parents can use to help their children learn more effectively, provide worksheets and games that teach motor skills to children in a fun way, and suggest lessons, tips, and projects that are specifically engaging for children to be well-rounded. We also hope to attract a large number of visitors by using dynamic images and rich material that is user-friendly. Another goal is to ensure that parents and children have a better knowledge of a topic, as well as to acquire new and improved methods of educating children, in order to develop a tiny thinker.
 


Content Structure
The Content structure, or Information Architecture (IA), is comprised of various parts and will depend on the complexity and size of your website content.

Site Map
-        Home
-        Activities
-        Workouts
-        Our Games
-        Products
§  DIY Toys
-        Education
§  Phonics
§  Numeric
§  Science
-        Blog
§  Projects
§  Tips
§  Lessons
-        About Us
Content Types
A website can contain many distinct types of content. However, for this project the following content types were created:
-        Children Information
-        Curricular Activities
-        Children Workouts
-        Children Games
-        Children DIY Toys
-        Phonics
-        Numeric
-        Science
-        Blog
Page Templates
A page template is a specific layout of information.  However, for this project, many varieties of templates were implemented.
-        Home – List all the important information that can be accessed accordingly. 
 
-        Activities / Workouts / Our Games – The Activities page lists all of the curricular activities that parents can do to improve learning. Workout is a subpage of Activities that helps children become more active in order to activate their brains and prepare them for learning. Group Games is a subpage of activities that showcases games that children can play in teams to help them learn more effectively.
 
-        Products / DIY Toys – The Products page contains items that parents can construct with their children to demonstrate the importance of why it is necessary, as well as to aid in the development of children's motor skills. The DIY Toys page contains a collection of homemade toys that parents and children can make with household items.
 
-        Education / Phonics/ Numeric /  Science – The Education page consist of resources  for teaching children comprehension skills. Phonics is a subpage of education that shows how to teach children to read. Numeric is a subpage of education that demonstrates how to teach math to kindergarten children. Science is a subpage of education that shows how to teach science to children.
 
-        Blog / Projects/ Tips/ Lesson -  The blog pages gives the option to choose which post to be displayed. Projects is a blog subpage that is a custom post type that posts projects that parents can undertake with their children to achieve learning in various areas such as science, math, and phonics. Tips is a blog subpage with a custom post type that features tips for parents to assist kindergarteners to learn. The blog's lesson page is a special post type that contains lessons that parents may use to teach their children science, math, and phonics.
 
-        About Us – The About Us page pages gives details of the founder of the website. Also gives information on why the website was created.
 
 

Website Design
For the website's design, we looked at a variety of themes to pick the one that best fit the project's description. The decision was made to adopt " Kindergarten Education" as the theme for the website design.
Design Theme: https://wordpress.org/themes/kindergarten-education/ 
 Rating: 4.5 out of 5 stars
The colors used in this theme corresponded to the suitability of the chosen topic, which was one of the reasons for choosing it. Colors captivate children, thus a multicolor website will draw in more visitors.

 
 
 
 
 
 
 
 
 
 
Functionality
Custom Queries
On the following pages, custom queries were used: home, project, lesson, and tips. The three custom post types are displayed on the home page, with a condition of two posts in the sidebar box. The two posts are presented in the project, with a sidebar of the two other custom post types, tips, and lessons, on the sidebar, with the most recent post displayed. The lesson pages presented two posts on the page, with the other two custom post kinds, projects, and tips, displayed in the sidebar, along with the most recent post. The information is displayed on the single lesson page with a custom query to show the related fields that are associated with it . Two posts are displayed on the tips page, with a sidebar including the two other custom post types, projects, and lessons, with the most recent post being displayed.
The custom queries were used on the following pages are:
Home
<?php
        	 $homepagePost = new WP_Query(array(
        	'posts_per_page' => 2,
        	'post_type' => 'lesson'
        	));    	                                                                                            	
        	while($homepagePost->have_posts()){
        	$homepagePost->the_post();?>
        	<a href="<?php the_permalink();?>">
                    	<li> <?php the_title(); ?> </li>
        	</a>
        	<?php }
        	?>

<?php
        	 $homepagePost = new WP_Query(array(
        	'posts_per_page' => 2,
        	'post_type' => 'tip'
        	));    	                                                                                            	
        	while($homepagePost->have_posts()){
        	$homepagePost->the_post();?>
        	<a href="<?php the_permalink();?>">
                    	<li> <?php the_title(); ?> </li>
        	</a>
        	<?php }
        	?>
<?php
        	 $homepagePost = new WP_Query(array(
        	'posts_per_page' => 2,
        	'post_type' => 'project'
        	));    	                                                                                            	
        	while($homepagePost->have_posts()){
        	$homepagePost->the_post();?>
        	<a href="<?php the_permalink();?>">
                    	<li> <?php the_title(); ?> </li>
        	</a>
        	<?php }
        	?>
Project
<?php
$archiveProject = new WP_Query(array(
             	                           'posts_per_page' => 2,
                                            'post_type' => 'lesson'
                                        	));
                                            	while($archiveProject ->have_posts()){
                                	        	$ archiveProject ->the_post();?>
                    	        	        	<a href="<?php the_permalink();?>">
                    	        	        	        	<li> <?php the_title(); ?> </li>
                                	        	</a>
                    	        	        	<?php }
                                	        	?>
 
<?php
$archiveProject = new WP_Query(array(
             	                           'posts_per_page' => 2,
                                            'post_type' => 'tip'
                                        	));
                                            	while($archiveProject ->have_posts()){
                                	        	$ archiveProject ->the_post();?>
                    	        	        	<a href="<?php the_permalink();?>">
                    	        	        	        	<li> <?php the_title(); ?> </li>
                                	        	</a>
                    	        	        	<?php }
                                	        	?>
Lesson
<?php
$archiveLesson = new WP_Query(array(
                                            'posts_per_page' => 2,
                                            'post_type' => 'project'
                                        	));
                                	        	while($archiveLesson->have_posts()){
                                	        	$archiveLesson->the_post();?>
                    	        	        	<a href="<?php the_permalink();?>">
                    	        	        	        	<li> <?php the_title(); ?> </li>
                                	        	</a>
                    	        	        	<?php }
                                	        	?>
<?php
$archiveLesson = new WP_Query(array(
                                            'posts_per_page' => 2,
                                            'post_type' => 'tip'
                                        	));
                                	        	while($archiveLesson->have_posts()){
                                	        	$archiveLesson->the_post();?>
                    	        	        	<a href="<?php the_permalink();?>">
                    	        	        	        	<li> <?php the_title(); ?> </li>
                                	        	</a>
                    	        	        	<?php }
                                	        	?>
<?php
   	$relatedTips = get_field('related_programs');// array of post objects
    	if($relatedTips){
     	echo '<hr class="section-break">';
     	echo '<h2 class="headline headline--medium">Related Tip(s)</h2>';
     	echo '<ul class="link-list min-list">';
      	foreach($relatedTips as $tip){ //for each a post object
      	?>
      	<li><a href="<?php echo get_the_permalink($tip);?>">
            	<?php echo get_the_title($tip);?>
          	</a>
       	</li>  
       	<?php }
 
            	}
             	echo '</ul>';
        	?>
Tips
<?php
$archiveTip= new WP_Query(array(
                                            'posts_per_page' => 2,
                                            'post_type' => 'lesson'
                                        	));
                                	        	while($archiveTip->have_posts()){
                                	        	$archiveTip->the_post();?>
                    	        	        	<a href="<?php the_permalink();?>">
                    	        	        	        	<li> <?php the_title(); ?> </li>
                                	        	</a>
                    	        	        	<?php }
                                	        	?>
 
<?php
$archiveTip= new WP_Query(array(
                                            'posts_per_page' => 2,
                                            'post_type' => 'project'
                                        	));
                                	        	while($archiveTip->have_posts()){
                                	        	$archiveTip->the_post();?>
                    	        	        	<a href="<?php the_permalink();?>">
                    	        	        	        	<li> <?php the_title(); ?> </li>
                                	        	</a>
                    	        	        	<?php }
      	        	?>

User Roles
The following user roles were created on the website:
Admin - Has full access, No restrictions
Student- Restricted access and is able to view projects, tips, and lessons
Parent - Restricted access and is able to view/ edit projects, tips, and lessons. 
Teacher - Has restricted access but can edit, delete and view projects, tips, and lessons

Search
 The live search feature is fully functional. However, we use the search that came with the theme.


