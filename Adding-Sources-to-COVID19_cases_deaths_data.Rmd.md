Run the first two chunks to load the rex_clean function, the admin0, admin1, admin2 datasets, and the needed packages. 

In the country section:
- Read in the relevant data file as `openXX` where "XX" is the [ISO31661 country code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2). 
- Change into date-location format `openXX_long` with the following transformation: (see [dateformat](https://www.rdocumentation.org/packages/lubridate/versions/1.7.4/topics/ymd))
```{r}
openXX_long <- openXX %>%
                # mutate(date_asdate = [dateformat]([datecolumn])) %>% 
                mutate(date_asdate = ymd(date)) %>% 
                 mutate(admin0_name_original=[column/string/blank]) %>%
                 mutate(admin1_name_original=[column/string/blank])  %>%
                 mutate(admin2_name_original=[column/string/blank])  %>%
                 mutate(admin0_name_clean=admin0_name_original %>% rex_clean()) %>%
                 mutate(admin1_name_clean=admin1_name_original %>% rex_clean()) %>%
                 mutate(admin2_name_clean=admin2_name_original %>% rex_clean()) %>%
                 rex_admin_function()
```



