The schema file is a yaml file.  
    
    Table.Name:
      description: "This is the table description."
      db_table_name: TABLE_NAME
      class: Kula\Class
      qualified: [Organization, Term]
      timestamps: true
      fields:
         FieldName:
            description: "This is the field description."
            primary: true
            parent: Table.Name.FieldName
            db_column_name: COLUMN_NAME
            db_column_type: varchar, char, int, text, decimal, date, datetime
            db_column_length: 10
            db_column_precision: 3
            db_column_null: true
            class: Kula\Class
            field_type: text, textarea, date, datetime, checkbox, select, chooser, lookup
            field_size: 10
            field_cols: 40
            field_rows: 30
            chooser_class: Kula\Class
            lookup: Lookup.Namespace.Lookup
            column_name: "Column Name"
            label_name: "Label Name"
            label_position: l, r, t, b
            update_field: Table.Name.FieldName
            