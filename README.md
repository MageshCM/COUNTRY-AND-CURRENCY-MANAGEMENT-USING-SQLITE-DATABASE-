# EXPERIMENT: COUNTRY AND CURRENCY MANAGEMENT USING SQLITE DATABASE

## AIM
To develop an Android application using Java and SQLite Database to store country names and their respective currencies in a ListView and perform CRUD operations such as inserting, displaying, updating, and deleting records.

## ALGORITHM

1. Create a new Android Studio project using Java.
2. Create five Java classes: `DatabaseHelper.java`, `DBManager.java`, `CountryListActivity.java`, `AddCountryActivity.java`, and `ModifyCountryActivity.java`.
3. Create an SQLite database using the `SQLiteOpenHelper` class.
4. Create a Country table with three columns: ID, Country Name, and Currency.
5. Implement database operations in `DBManager.java`:
   - Insert records using `insert()`.
   - Retrieve records using `query()`.
   - Update records using `update()`.
   - Delete records using `delete()`.
6. Design the main activity with a ListView to display country names and currencies.
7. Implement the Add Country activity to accept country name and currency and save them into SQLite.
8. Implement the Modify Country activity to retrieve the selected record using its ID.
9. Allow users to modify existing country details using the Update button.
10. Allow users to remove records using the Delete button.
11. Refresh the ListView whenever a record is added, updated, or deleted.
12. Run the application and verify all CRUD operations.

## PROGRAMS

### 1. DatabaseHelper.java

```java
package com.example.countrycurrency;

import android.content.Context;
import android.database.sqlite.SQLiteDatabase;
import android.database.sqlite.SQLiteOpenHelper;

public class DatabaseHelper extends SQLiteOpenHelper {

    private static final String DATABASE_NAME = "CountryDB";
    private static final int DATABASE_VERSION = 1;

    public static final String TABLE_NAME = "Country";
    public static final String COL_ID = "id";
    public static final String COL_NAME = "country_name";
    public static final String COL_CURRENCY = "currency";

    private static final String CREATE_TABLE =
            "CREATE TABLE " + TABLE_NAME + " (" +
                    COL_ID + " INTEGER PRIMARY KEY AUTOINCREMENT, " +
                    COL_NAME + " TEXT, " +
                    COL_CURRENCY + " TEXT)";

    public DatabaseHelper(Context context) {
        super(context, DATABASE_NAME, null, DATABASE_VERSION);
    }

    @Override
    public void onCreate(SQLiteDatabase db) {
        db.execSQL(CREATE_TABLE);
    }

    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
        db.execSQL("DROP TABLE IF EXISTS " + TABLE_NAME);
        onCreate(db);
    }
}
```

### 2. DBManager.java

```java
package com.example.countrycurrency;

import android.content.ContentValues;
import android.content.Context;
import android.database.Cursor;
import android.database.sqlite.SQLiteDatabase;

import java.util.ArrayList;
import java.util.HashMap;

public class DBManager {

    private DatabaseHelper helper;
    private SQLiteDatabase database;

    public DBManager(Context context) {
        helper = new DatabaseHelper(context);
    }

    public DBManager open() {
        database = helper.getWritableDatabase();
        return this;
    }

    public void close() {
        helper.close();
    }

    public long insert(String country, String currency) {

        ContentValues values = new ContentValues();
        values.put(DatabaseHelper.COL_NAME, country);
        values.put(DatabaseHelper.COL_CURRENCY, currency);

        return database.insert(DatabaseHelper.TABLE_NAME, null, values);
    }

    public ArrayList<HashMap<String, String>> getAllCountries() {

        ArrayList<HashMap<String, String>> list = new ArrayList<>();

        Cursor cursor = database.query(
                DatabaseHelper.TABLE_NAME,
                null, null, null, null, null,
                DatabaseHelper.COL_ID + " DESC"
        );

        if (cursor.moveToFirst()) {
            do {
                HashMap<String, String> map = new HashMap<>();

                map.put("id", cursor.getString(
                        cursor.getColumnIndexOrThrow(DatabaseHelper.COL_ID)));

                map.put("name", cursor.getString(
                        cursor.getColumnIndexOrThrow(DatabaseHelper.COL_NAME)));

                map.put("currency", cursor.getString(
                        cursor.getColumnIndexOrThrow(DatabaseHelper.COL_CURRENCY)));

                list.add(map);

            } while (cursor.moveToNext());
        }

        cursor.close();
        return list;
    }

    public HashMap<String, String> getCountry(long id) {

        HashMap<String, String> map = new HashMap<>();

        Cursor cursor = database.query(
                DatabaseHelper.TABLE_NAME,
                null,
                DatabaseHelper.COL_ID + "=?",
                new String[]{String.valueOf(id)},
                null, null, null
        );

        if (cursor.moveToFirst()) {
            map.put("id", cursor.getString(
                    cursor.getColumnIndexOrThrow(DatabaseHelper.COL_ID)));

            map.put("name", cursor.getString(
                    cursor.getColumnIndexOrThrow(DatabaseHelper.COL_NAME)));

            map.put("currency", cursor.getString(
                    cursor.getColumnIndexOrThrow(DatabaseHelper.COL_CURRENCY)));
        }

        cursor.close();
        return map;
    }

    public int update(long id, String country, String currency) {

        ContentValues values = new ContentValues();
        values.put(DatabaseHelper.COL_NAME, country);
        values.put(DatabaseHelper.COL_CURRENCY, currency);

        return database.update(
                DatabaseHelper.TABLE_NAME,
                values,
                DatabaseHelper.COL_ID + "=?",
                new String[]{String.valueOf(id)}
        );
    }

    public int delete(long id) {

        return database.delete(
                DatabaseHelper.TABLE_NAME,
                DatabaseHelper.COL_ID + "=?",
                new String[]{String.valueOf(id)}
        );
    }
}
```

### 3. CountryListActivity.java

```java
package com.example.countrycurrency;

import android.app.Activity;
import android.content.Intent;
import android.os.Bundle;
import android.widget.Button;
import android.widget.ListView;
import android.widget.SimpleAdapter;

import java.util.ArrayList;
import java.util.HashMap;

public class CountryListActivity extends Activity {

    DBManager dbManager;
    ListView listView;
    Button btnAdd;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_country_list);

        listView = findViewById(R.id.listView);
        btnAdd = findViewById(R.id.btnAdd);

        dbManager = new DBManager(this);
        dbManager.open();

        btnAdd.setOnClickListener(v -> {
            Intent intent = new Intent(
                    CountryListActivity.this,
                    AddCountryActivity.class
            );
            startActivity(intent);
        });

        listView.setOnItemClickListener((parent, view, position, id) -> {

            HashMap<String, String> item =
                    (HashMap<String, String>) parent.getItemAtPosition(position);

            Intent intent = new Intent(
                    CountryListActivity.this,
                    ModifyCountryActivity.class
            );

            intent.putExtra("id", Long.parseLong(item.get("id")));
            startActivity(intent);
        });
    }

    private void loadCountries() {

        ArrayList<HashMap<String, String>> countryList =
                dbManager.getAllCountries();

        SimpleAdapter adapter = new SimpleAdapter(
                this,
                countryList,
                R.layout.row_country,
                new String[]{"name", "currency"},
                new int[]{R.id.txtCountry, R.id.txtCurrency}
        );

        listView.setAdapter(adapter);
    }

    @Override
    protected void onResume() {
        super.onResume();
        loadCountries();
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        dbManager.close();
    }
}
```

### 4. AddCountryActivity.java

```java
package com.example.countrycurrency;

import android.app.Activity;
import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;

public class AddCountryActivity extends Activity {

    EditText edtCountry, edtCurrency;
    Button btnSave;
    DBManager dbManager;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_add_country);

        edtCountry = findViewById(R.id.edtCountry);
        edtCurrency = findViewById(R.id.edtCurrency);
        btnSave = findViewById(R.id.btnSave);

        dbManager = new DBManager(this);
        dbManager.open();

        btnSave.setOnClickListener(v -> {

            String country = edtCountry.getText().toString().trim();
            String currency = edtCurrency.getText().toString().trim();

            if (country.isEmpty() || currency.isEmpty()) {
                Toast.makeText(this, "Please enter all details",
                        Toast.LENGTH_SHORT).show();
            } else {

                long result = dbManager.insert(country, currency);

                if (result != -1) {
                    Toast.makeText(this, "Country Added Successfully",
                            Toast.LENGTH_SHORT).show();
                    finish();
                } else {
                    Toast.makeText(this, "Insertion Failed",
                            Toast.LENGTH_SHORT).show();
                }
            }
        });
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        dbManager.close();
    }
}
```

### 5. ModifyCountryActivity.java

```java
package com.example.countrycurrency;

import android.app.Activity;
import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;

import java.util.HashMap;

public class ModifyCountryActivity extends Activity {

    EditText edtCountry, edtCurrency;
    Button btnUpdate, btnDelete;
    DBManager dbManager;
    long countryId;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_modify_country);

        edtCountry = findViewById(R.id.edtCountry);
        edtCurrency = findViewById(R.id.edtCurrency);
        btnUpdate = findViewById(R.id.btnUpdate);
        btnDelete = findViewById(R.id.btnDelete);

        countryId = getIntent().getLongExtra("id", -1);

        dbManager = new DBManager(this);
        dbManager.open();

        HashMap<String, String> country =
                dbManager.getCountry(countryId);

        edtCountry.setText(country.get("name"));
        edtCurrency.setText(country.get("currency"));

        btnUpdate.setOnClickListener(v -> {

            String name = edtCountry.getText().toString().trim();
            String currency = edtCurrency.getText().toString().trim();

            if (name.isEmpty() || currency.isEmpty()) {
                Toast.makeText(this, "Please enter all details",
                        Toast.LENGTH_SHORT).show();
            } else {

                int result = dbManager.update(countryId, name, currency);

                if (result > 0) {
                    Toast.makeText(this, "Record Updated Successfully",
                            Toast.LENGTH_SHORT).show();
                    finish();
                } else {
                    Toast.makeText(this, "Update Failed",
                            Toast.LENGTH_SHORT).show();
                }
            }
        });

        btnDelete.setOnClickListener(v -> {

            int result = dbManager.delete(countryId);

            if (result > 0) {
                Toast.makeText(this, "Record Deleted Successfully",
                        Toast.LENGTH_SHORT).show();
                finish();
            } else {
                Toast.makeText(this, "Delete Failed",
                        Toast.LENGTH_SHORT).show();
            }
        });
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        dbManager.close();
    }
}
```

### 6. XML Layout Files

**activity_country_list.xml**

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <TextView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Country and Currency Management"
        android:textSize="22sp"
        android:textStyle="bold"
        android:gravity="center"
        android:padding="15dp"/>

    <Button
        android:id="@+id/btnAdd"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Add Country"/>

    <ListView
        android:id="@+id/listView"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:dividerHeight="1dp"/>

</LinearLayout>
```

**row_country.xml**

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical"
    android:padding="15dp">

    <TextView
        android:id="@+id/txtCountry"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Country Name"
        android:textSize="20sp"
        android:textStyle="bold"/>

    <TextView
        android:id="@+id/txtCurrency"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Currency"
        android:textSize="16sp"/>

</LinearLayout>
```

**activity_add_country.xml**

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="20dp">

    <TextView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Add New Country"
        android:textSize="24sp"
        android:textStyle="bold"
        android:gravity="center"
        android:padding="15dp"/>

    <EditText
        android:id="@+id/edtCountry"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter Country Name"
        android:inputType="textCapWords"/>

    <EditText
        android:id="@+id/edtCurrency"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter Currency"
        android:inputType="textCapWords"/>

    <Button
        android:id="@+id/btnSave"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Save Country"/>

</LinearLayout>
```

**activity_modify_country.xml**

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="20dp">

    <TextView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Modify Country"
        android:textSize="24sp"
        android:textStyle="bold"
        android:gravity="center"
        android:padding="15dp"/>

    <EditText
        android:id="@+id/edtCountry"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Country Name"
        android:inputType="textCapWords"/>

    <EditText
        android:id="@+id/edtCurrency"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Currency"
        android:inputType="textCapWords"/>

    <Button
        android:id="@+id/btnUpdate"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Update Country"/>

    <Button
        android:id="@+id/btnDelete"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Delete Country"/>

</LinearLayout>
```

## RESULT

Thus, the Android application for managing country names and their respective currencies using SQLite Database was successfully developed and executed. The application performs Create, Read, Update, and Delete (CRUD) operations and displays the stored country records using a ListView.
