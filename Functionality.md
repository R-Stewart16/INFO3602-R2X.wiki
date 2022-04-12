## Custom Queries-
The custom queries used on our website were:
* This custom query is to show pasts users and their testimonials on our services and in general, our website and is presented on the homepage.

<?php
 $args = array( 'post_type' => 'testimonials' );
     $loop = new WP_Query( $args );
      while ( $loop->have_posts() ) : $loop->the_post();?>
        <h3><?php the_title(); ?></h3>
           <?php the_content(); ?>
      <?php endwhile; ?>

* This custom query deals with all related services past customers experienced with R^2X.

             <?php 
             $relatedServices = get_field('related_services');// array of post objects
              if($relatedservices){
              echo '<h2 class="headline headline--medium">Related Services</h2>';
              foreach($relatedServices as $service){ //for each a post object
              ?>          
             <h3><a href="<?php echo get_the_permalink($service);?>">
             <?php echo get_the_post_thumbnail($service);?>
             <?php echo get_the_title($service);?>



## User Roles-
* Hairdressing Advisor: This role can edit published posts, publish and read posts.
* Blog Editor: This role can edit, publish and read posts.
* Administrator: All permission granted.
* Contributor: Admin dashboard is invisible to this user, and they can only edit their content as well as read.
* Author: This role can edit, delete and read all posts. 

## Live Search-
 A Live search was implemented on the navigation bar of our website so wherever a user is on the site, they can search up any information they would like to query on. This was done by using jQuery that accessed WordPress JSON data and several JavaScript files to get the search to be functional. Once there is a match on our website, it will be rendered on the html page. Although it does not conform to the chosen website like we wanted it to, it still does what it is required to do, render results based on user queries. 

## Breadcrumbing-
This was used on our page banner so that once a user is on a child page, they can nevigate back to their parent page.
<?php 
    $theParent = wp_get_post_parent_ID(get_the_ID());
     if($theParent){ ?>
      <div style="text-align:right;">
      <p><a href="<?php echo get_permalink($theParent); ?>">
      <i class="fa fa-home" aria-hidden="true"></i> Back to <?php echo get_the_title($theParent); ?> | </a> 
      <span class="metabox__main"><?php echo the_title(); ?></span></p>
      </div>
<?php } ?>

## Signup and Login- 
Users are able to create an account with us, once the user is an admin, they would have access to the admin dashboard if not, only the website they will have access to. 

## Booking an Appointment-
A plugin was used to achieved its functionality since there was limited time for us to get any coding done for it.