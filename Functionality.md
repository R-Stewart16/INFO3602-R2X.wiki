### Custom Queries-
The custom queries used on our website were:
1. 
2. 
3. 
4.


### User Roles- The main users involved in our website are .

### Live Search-

### Breadcrumbing-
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