Conventions – in case the user select multiple files or folders,
This functions won't works.

<table border="1">
    <tr>
        <th>Function Name</th>
        <th>Description</th>
        <th>Available on</th>
    </tr>
    <tr>
        <td> Add Item</td>
        <td> 
            <ul>
                <li>Add item file to master file.</li>
                <li>item to other files.</li>
            </ul>
            <br>

            Examples: <br>
                        
            Add item to master file in Path: "SiteName\Content\Modules\Folder\Master.html".
            
            <br><br>

            Will give this result: <br>
                        
            "SiteName\Content\Modules\Folder\Item.html".
            
            <br><br>          
       
            Add item to other files: <br>
                        
            "SiteName\Content\Modules\Folder\edit.html".

            <br><br>
                        
            Will give this result: <br>
                        
            "SiteName\Content\Modules\Folder\edit.item.html".

            <br><br>

            <b>NOTE:</b> This fuction won't work if one of this scenarios happen:
            <ul>
                <li>Open item to folder.</li>
                <li>Open item to item file.</li>
                <li>Open item to existing item file.</li>
                <li>Open item to config file.</li>
            </ul>
        </td>
        <td>Context menu or sidebar.</td>
    </tr>
    <tr>
        <td>Go to Item</td>
        <td>
            <ul>
                <li>Goes to item file from some file from some file and open him in new window.</li>
            </ul>
            <br>
            <b>NOTE:</b> <br>
            This function won't work if one of this scenarios happen: <br>

            <ul>
                <li>It's item file.</li>
            </ul>
        </td>
        <td>Context menu, side bar, Ctrl+keypad7.</td>
        <tr>
            <td>Go To Master</td>
            <td>
                <ul>
                    <li>Goes to master file from item file.</li>
                    <li>Goes to master from config file.</li>
                </ul>
                <br>
               <b>NOTE:</b> <br>
                This function won't work if one of this scenarios happen:
                <ul>
                    <li>It's '$.config' file.</li>
                </ul>
            </td>
            <td>Context menu, sidebar, Ctrl+keypad8.</td>
        </tr>

        <tr>
            <td>Add Config</td>
            <td>
                <ul>
                    <li>When on folder this function open file '$.config' in root folder.</li>
                    <li>When on file, open new file with the same folder name in config folder that locate in the site folder.</li>
                </ul>
                <br>
                Examples: <br>
                If we have this file: <br>
                "SiteName\Content\Modules\Folder\edit.html". <br><br>
                The result will be: <br>
                "SiteName\Config\Folder\edit.config". <br><br>

                <b>NOTE:</b> <br>
                This function won't work if one of this scenarios happen: <br>

                <ul>
                    <li>It's item file.</li>
                    <li>I'ts config file.</li>
                    <li>If there is existing '$.config'.</li>
                </ul>
            </td>
            <td>Context menu or sidebar.</td>
        </tr>

        <tr>
            <td>Go To Config</td>
            <td>
                <ul>
                    <li>Goes to config file.</li>
                </ul>
                <br>
               <b>NOTE:</b><br>
                This function won't work if one of this scenarios happen: <br>
                <ul>
                    <li>I'ts config file.</li>
                    <li>I'ts item file.</li>
                </ul>
            </td>
            <td>Context menu, sidebar, Ctrl+keypad9.</td>
        </tr>

        <tr>
            <td>Add Duplicate File</td>
            <td>
                <ul>
                    <li>Add duplicate file with the same content and open him in new window.</li>
                </ul>
                <br>
                Examples: <br>
                Add duplicate to master file in path: <br>
                "SiteName\Content\Modules\Folder\Master.html".
                <br><br>
                Will give this result: <br>
                "SiteName\Content\Modules\Folder\item.disabled.html". <br><br>

                <b>NOTE:</b> <br>
                This function won't work if one of this scenarios happen: <br>
                <ul>
                    <li>I'ts duplicate file.</li>
                    <li>Has duplicate file.</li>
                    <li>I'ts strudel file.</li>
                    <li>Has strudel file.</li>
                </ul>
                
                (Strudel was the old pattern to write duplicate file instead '.disabled').
            </td>
            <td>Context menu, sidebar, Ctrl+keypad6.</td>
        </tr>

        <tr>
            <td>Go To Module</td>
            <td>
                Open list of files that have the 'folder\module' from one of this inputs: <br>
                <ul>
                    <li><code>[[Module\template]]</code>.</li>
                    <li><code>[[$script src="/content/js/somefile.min.js"]]</code>.</li>
                    <li><code>[[template module='pageimages' file='sitemap']]</code>.</li>
                    <li><code>[[ui type='text' field='name' class='editor_field_input_small']]</code>.</li>
                </ul>
                <br>
                Examples: <br>
                <ul>
                    <li>For the first input from above, the output will be "SiteName\Content\Modules\template.html".</li>
                    <li>"SiteName\Content\js\somefile.min.js".</li>
                </ul>
            </td>
            <td>Context menu, Ctrl+keypad4.</td>
        </tr>

    </tr>
</table>

