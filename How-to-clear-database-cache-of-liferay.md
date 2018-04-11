I developed a portlet for liferay. It is a simple portlet. It just retrieves data from database. But when I tryed to delete or add items to table, page will not change after I refreshed it. I knew the reason. And I tryed to modify some configuration. But it is no use. So I added code to portlet to clear database and it worked. I used this function to clear database cache:
**CacheRegistryUtil.clear()**
After I did it, I redeployed the project to my local server(win7). It worked. But it didn't work on cloud server. After I **restarted cloud server**(linux), problem was got rid off. 
