The schema file is a yaml file.  
    Table.Name:
      db_table_name: TABLE_NAME
      timestamps: true
      validator: Kula\Class
      fields:
         FieldName:
            description: "This is the field description."
            primary: true
            parent: FieldName
            db_column_name: COLUMN_NAME
            db_column_type: varchar, char, int, text, decimal, date, datetime
            db_column_length: 10
            db_column_precision: 3
            
            display_name: Field Name
            