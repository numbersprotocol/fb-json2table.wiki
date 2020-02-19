## How to use the library
                                                                                                                                              
1. Load json                                                                    
                                                                                
    you can load json by your own method, or use the function we write for Facebook json to handling mojibake.
                                                                                
    ```                                                                         
    from fbjson2table.func_lib import parse_fb_json                             
                                                                                
    json_content = parse_fb_json($PATH_OF_JSON)                                 
    ```                                                                         
                                                                                
2. Feed the json content into "TempDFs", and take a look of "TempDFs.df_list" and "TempDFs.table_name_list",
                                                                                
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
                                                                                