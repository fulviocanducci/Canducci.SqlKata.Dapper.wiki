## Operation

### 1. Connection

 ***1.1. MySql***

    string strConnection = "Server=localhost;Database=testdb;Uid=root;Pwd=senha;SslMode=none";
    MySqlConnection connection = new MySqlConnection(strConnection);

 ***1.2. Postgres***
   
    string strConnection = "Server=127.0.0.1;Port=5432;Database=postgres;User Id=postgres;Password=senha;";    
    NpgsqlConnection connection = new NpgsqlConnection(strConnection);

 ***1.3. SqlServer***

    string strConnection = "Server=.\\SqlExpress;Database=Test;User Id=sa;Password=senha;";
    SqlConnection connection = new SqlConnection(strConnection);

### 2. Table

	CREATE TABLE [Credit](
		[Id] [int] IDENTITY(1,1) NOT NULL,
		[Description] [varchar](50) NOT NULL,
		[Created] [date] NULL,
	 CONSTRAINT [PK_Credit] PRIMARY KEY CLUSTERED ([Id] ASC)) ON [PRIMARY]

### 3. Model

	public class Credit
	{
		public Credit() { }		
		public int Id { get; set; }
		public string Description { get; set; }
		public DateTime? Created { get; set; }
	}
### 4. Insert

    var id = connection
        .SoftBuild()
        .From("Credit")
        .Insert(new Dictionary<string, object>
        {
            ["Description"] = credit.Description,
            ["Created"] = credit.Created
        })
        .SaveInsert<int>();
 

<sup>**Note**: **the `id` contains the value entered in the bank in the auto increment field.**</sup>

### 5. Update

	connection
		.SoftBuild()
		.From("Credit")
		.Where("Id", credit.Id)
		.Update(new Dictionary<string, object>
		{
			["Description"] = credit.Description,
			["Created"] = credit.Created
		})
		.SaveUpdate();

### 6. Delete

	connection
		.SoftBuild()
		.From("Credit")
		.Where("id", id)
		.Delete()
		.SaveUpdate();

### 7. Find

	connection
		.SoftBuild()
		.From("Credit")
		.Where("Id", id)
		.FindOne<Credit>()

### 8. List

    IEnumerable<Credit> model = connection
                .SoftBuild()
                .From("Credit")
                .OrderBy("Description")                
                .List<Credit>();