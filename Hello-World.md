## How to use the library
                                                                                                                                              
1. load json                                                                    
                                                                                
    you can load json by your own method, or use the function we write for Facebook json to handling mojibake.
                                                                                
    ```                                                                         
    from fbjson2table.func_lib import parse_fb_json                             
                                                                                
    json_content = parse_fb_json($PATH_OF_JSON)                                 
    ```                                                                         
                                                                                
2. feed it into "TempDFs", and take a look of "TempDFs.df_list" and "TempDFs.table_name_list",
                                                                                
    ```                                                                         
    from tabulate import tabulate                                               
    from fbjson2table.table_class import TempDFs                                
                                                                                
    temp_dfs = TempDFs(json_content)                                            
    for df, table_name in zip(temp_dfs.df_list, temp_dfs.table_name_list):      
        print(table_name, ':')                                                  
        print(tabulate(df, headers='keys', tablefmt='psql'), '\n')              
    ```                                                                         
                                                                                
    here is example of [json_content](https://github.com/numbersprotocol/fb-json2table/blob/master/example/example_json_content.json)
                                                                                
    here is example of [TempDFs.df_list and TempDFs.table_name_list](https://github.com/numbersprotocol/fb-json2table/blob/master/example/example_df_list.txt)
                                                                                
    #### explanation:                                                           
                                                                                
    Every df has its own name, the first df is default named with "temp", for the follownig dfs will concat "__DICT_KEY "
    as suffix.                                                                  
                                                                                
    Every df has id of its own "depth(peeling)", and all ids of connected upper layer. The id of first depth is always named "id_0", and the
    following id is named with "id_DICT_KEY_DEPTH", example: "id_attachment_1". 
                                                                                
    With the ids, we can do the "join" operation. For example, if we want to put "uri" of "media" and "timestamp" of posts in same table,
    the code will like:                                                         
                                                                                
    ```                                                                         
    top_df = temp_posts_dfs[0].set_index("id_0", drop=False)                    
    append_df = temp_posts_df[4].set_index("id_0", drop=False)                  
                                                                                
    wanted_df = top_df.join(append_df) # What we want                           
    ```                                                                         
                                                                                
    If you are lazy to find where is the data you want, and you confirm that the data is one-to-one relationship with "top_df",
    you can use "merge_one_to_one_sub_df."                                      
                                                                                
    example:                                                                    
                                                                                
    ```                                                                         
    one_to_one_df = temp_dfs.merge_one_to_one_sub_df(                           
                    temp_dfs.df_list,                                           
                    temp_dfs.table_name_list,                                   
                    temp_dfs.id_column_names_list,                              
                    start_peeling=0) # start_peeling is the index of df we want to set as "top_df" in df_list
    ```                                                                         
                                                                                
    note: in the "one_to_one_df", all column names of sub dfs will concat its depth dict key as prefix. For example,
    "id_media_3" => "media_id_media_3".                                         
