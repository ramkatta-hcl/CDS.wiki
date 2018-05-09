``/* simpe thread creation */

  1 #include <stdio.h>
  2 #include <pthread.h>
  3 #include <stdlib.h>
  4 
  5 void *thread_function() {
  6     printf("I am in thread\n");
  7 }
  8 
  9 int main() {
 10 
 11     pthread_t id;
 12     int ret;
 13     void *thread_result;
 14 
 15     ret = pthread_create(&id, NULL, &thread_function, NULL);
 16     if (ret!=0) {
 17         printf("Thread creation failed\n");
 18     } else {
 19         printf("Thread creation success full\n");
 20     }
 21     printf("I am in main\n");
 22     ret = pthread_join(id, &thread_result);
 23     if (ret!=0) {
 24         printf("Thread join failed\n");
 25         exit(0);
 26     }
 27 }

bgl-ads-938:655> gcc thread1.c -lpthread
bgl-ads-938:656> 
bgl-ads-938:656> ./a.out 
Thread creation success full
I am in main
I am in thread
bgl-ads-938:657> 