This library offers two main types of Material Design inspired Menus (so far.)
* **[LinearFABMenu](#linearfabmenu)** - this provides a menu that expands in a single direction (either left, right, up or down).
* **[MaterialFloatingActionButtonMenu](#materialfloatingactionbuttonmenu)** - I know it's a long name, but this menu provides a means to have a menu that pops out from a floating action button. It creates a circular pallate type menu that can rotate its children around the main button. 

## LinearFABMenu

### XML Layout Examples

* Default with LinearFABMenuItems
````xml
<com.devpaul.materiallibrary.menus.LinearFabMenu
        android:id="@+id/linearFabMenu"
        android:layout_height="wrap_content"
        android:layout_width="wrap_content"
        android:layout_gravity="center_vertical"
        app:lin_fab_exp_dir="horizontal"
        app:lin_fab_align="left">

        <com.devpaul.materiallibrary.menus.LinearFabMenuItem
            android:id="@+id/linear_menu_item_delete"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            app:lin_fab_item_icon="@android:drawable/ic_delete"/>

        <com.devpaul.materiallibrary.menus.LinearFabMenuItem
            android:id="@+id/linear_menu_item_info"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            app:lin_fab_item_icon="@android:drawable/ic_dialog_info"/>

        <com.devpaul.materiallibrary.menus.LinearFabMenuItem
            android:id="@+id/linear_menu_item_add"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            app:lin_fab_item_icon="@android:drawable/ic_menu_add"/>

    </com.devpaul.materiallibrary.menus.LinearFabMenu>
````

* Please note that you can **ONLY** use the `LinearFABMenuItem` class as a child of the `LinearFABMenu`. If you try to use another class as a child you'll get an error. 

#### XML Attributes
* `lin_fab_color_normal` : use this to set the normal color of the menu. 
* `lin_fab_item_padding` : use this to set the padding between items. 
* `lin_fab_icon` : use this to set the main icon of the menu.
* `lin_fab_exp_dir` : use this to set the direction that the menu expands. Can be `vertical` or `horizontal`
* `lin_fab_align` : use this to set the alignment of the menu `left`, `right`, `top`, and `bottom`. 
* `lin_fab_size` : use this to set the size of the menu, can either be `mini` or `normal`. 

## MaterialFloatingActionButtonMenu

````xml
<com.devpaul.materiallibrary.menus.MaterialFloatingActionButtonMenu
        android:id="@+id/material_float_action_button_menu"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="bottom|right">
        <com.devpaul.materiallibrary.menus.MaterialFABMenuItem
            android:id="@+id/mat_fab_item_delete"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            app:mat_fab_item_icon="@android:drawable/ic_input_delete"/>
        <com.devpaul.materiallibrary.menus.MaterialFABMenuItem
            android:id="@+id/mat_fab_item_play"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            app:mat_fab_item_icon="@android:drawable/ic_media_play"/>
        <com.devpaul.materiallibrary.menus.MaterialFABMenuItem
            android:id="@+id/mat_fab_disk"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            app:mat_fab_item_icon="@android:drawable/ic_popup_disk_full"/>
    </com.devpaul.materiallibrary.menus.MaterialFloatingActionButtonMenu>
````

* Please note that you can **ONLY** use the `MaterialFABMenuItem` as a child of the `MaterialFloatingActionButtonMenu`, if you try to use some other class you'll get an error. 

####XML Attributes
* `mat_fab_menu_color` : use this to set the color of the menu.
* `mat_fab_menu_showChildrenAlways` : use this to force all children to always be shown when the menu is inflated.