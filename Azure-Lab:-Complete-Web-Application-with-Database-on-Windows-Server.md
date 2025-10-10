# Azure Lab: Complete Web Application with Database on Windows Server

## **Scenario**
You are an IT administrator for **"TechStore Inc."**, a growing retail company. Management has asked you to deploy a new employee directory web application in Azure. The application must:
- Run on Windows Server 2019/2022
- Use a SQL database for storing employee information
- Be accessible via the internet securely
- Support future scaling

---

## **Architecture Overview**
- **Web Server**: Windows Server 2022 VM running IIS with ASP.NET
- **Database**: Azure SQL Database
- **Networking**: Virtual Network with NSG
- **Storage**: Managed Disks
- **Security**: RDP access control, SQL firewall rules

<img width="848" height="295" alt="image" src="https://github.com/user-attachments/assets/6cf673f1-81a7-431f-b423-63b0ded3f5eb" />

---

## **Lab Objectives**
By the end of this lab, you will have:
1. Created a Resource Group
2. Deployed a Windows Server 2022 VM
3. Created an Azure SQL Database
4. Configured IIS and deployed a web application
5. Connected the web app to the database
6. Tested the complete solution

---

## **Prerequisites**
- Active Azure subscription
- Basic knowledge of Windows Server
- RDP client installed on your computer

---

# **PHASE 1: Setup Azure Infrastructure**

## **Step 1: Create Resource Group**

1. Sign in to [Azure Portal](https://portal.azure.com)
2. Click **"Resource groups"** from the left menu
3. Click **"+ Create"**
4. Configure:
   - **Subscription**: Select your subscription
   - **Resource group**: `RG-TechStore-Prod`
   - **Region**: `East US` (or your preferred region)
5. Click **"Review + Create"** → **"Create"**

<img width="880" height="291" alt="image" src="https://github.com/user-attachments/assets/57a97b8c-3d0f-48ee-bbb0-3b3684f5e6ee" />

---

## **Step 2: Create Virtual Network**

1. Search for **"Virtual networks"** in the top search bar
2. Click **"+ Create"**
3. **Basics tab**:
   - **Resource group**: `RG-TechStore-Prod`
   - **Name**: `VNet-TechStore`
   - **Region**: `East US`
4. **IP Addresses tab**:
   - **IPv4 address space**: `10.0.0.0/16`
   - Click **"+ Add subnet"**:
     - **Subnet name**: `WebSubnet`
     - **Subnet address range**: `10.0.2.0/24`
   - Click **"Add"**
5. **Security tab**: Leave defaults
6. Click **"Review + Create"** → **"Create"**

<img width="635" height="227" alt="image" src="https://github.com/user-attachments/assets/ba4410c9-51c4-44b9-b50f-46869503f5cd" />

---

## **Step 3: Create Network Security Group (NSG)**

1. Search for **"Network security groups"**
2. Click **"+ Create"**
3. Configure:
   - **Resource group**: `RG-TechStore-Prod`
   - **Name**: `NSG-WebServer`
   - **Region**: `East US`
4. Click **"Review + Create"** → **"Create"**

<img width="768" height="203" alt="image" src="https://github.com/user-attachments/assets/2cc25c36-0202-4191-be8f-df23b97cf425" />

5. Once created, click **"Go to resource"**
6. Add inbound security rules:

<img width="789" height="520" alt="image" src="https://github.com/user-attachments/assets/a5fd4f51-9c23-4999-a314-8b56d98afaa9" />

### **Rule 1: Allow RDP**
- Click **"Inbound security rules"** → **"+ Add"**
  - **Source**: `0.0.0.0/0`
  - **Source port ranges**: `*`
  - **Destination**: `Any`
  - **Service**: `RDP`
  - **Destination port ranges**: `3389`
  - **Protocol**: `TCP`
  - **Action**: `Allow`
  - **Priority**: `300`
  - **Name**: `Allow-RDP`
- Click **"Add"**

<img width="558" height="870" alt="image" src="https://github.com/user-attachments/assets/ee804e64-b399-418d-a70b-00b015ede752" />

### **Rule 2: Allow HTTP**
- Click **"+ Add"**
  - **Source**: `Any`
  - **Source port ranges**: `*`
  - **Destination**: `Any`
  - **Service**: `HTTP`
  - **Destination port ranges**: `80`
  - **Protocol**: `TCP`
  - **Action**: `Allow`
  - **Priority**: `310`
  - **Name**: `Allow-HTTP`
- Click **"Add"**

<img width="559" height="820" alt="image" src="https://github.com/user-attachments/assets/e8f08ea6-d5ef-4f01-b37d-5c2e28070905" />

### **Rule 3: Allow HTTPS**
- Click **"+ Add"**
  - **Source**: `Any`
  - **Destination**: `Any`
  - **Service**: `HTTPS`
  - **Destination port ranges**: `443`
  - **Protocol**: `TCP`
  - **Action**: `Allow`
  - **Priority**: `320`
  - **Name**: `Allow-HTTPS`
- Click **"Add"**

<img width="560" height="826" alt="image" src="https://github.com/user-attachments/assets/f88819d2-e1bd-4da6-b0ef-ff76cfa72173" />

---

# **PHASE 2: Deploy Windows Server VM**

## **Step 4: Create Windows Server VM**

1. Search for **"Virtual machines"**
2. Click **"+ Create"** → **"Azure virtual machine"**

### **Basics Tab**:
- **Subscription**: Your subscription
- **Resource group**: `RG-TechStore-Prod`
- **Virtual machine name**: `VM-WebServer-01`
- **Region**: `East US`
- **Availability options**: `No infrastructure redundancy required`
- **Security type**: `Standard`
- **Image**: `Windows Server 2022 Datacenter: Azure Edition - x64 Gen2`
- **Size**: `Standard_B2s` (2 vCPUs, 4 GB RAM) - Click "See all sizes" if needed
- **Username**: `azureadmin`
- **Password**: Create a strong password (e.g., `TechStore@2024!`)
- **Confirm password**: Re-enter password
- **Public inbound ports**: `Allow selected ports`
- **Select inbound ports**: `RDP (3389)`
- **Licensing**: Check the box if you have Windows Server license

### **Disks Tab**:
- **OS disk type**: `Standard SSD`
- Leave other defaults

### **Networking Tab**:
- **Virtual network**: `VNet-TechStore`
- **Subnet**: `WebSubnet`
- **Public IP**: Create new → Name: `PIP-WebServer-01`
- **NIC network security group**: `Advanced`
- **Configure network security group**: Select `NSG-WebServer`
- **Delete public IP and NIC when VM is deleted**: Check this box

### **Management Tab**:
- **Enable auto-shutdown**: `On` (optional, set to 7:00 PM)
- **Boot diagnostics**: `Enable with managed storage account`

### **Monitoring, Advanced, Tags**: Leave defaults

3. Click **"Review + Create"**
4. Verify all settings
5. Click **"Create"**
6. **Wait 5-10 minutes** for deployment to complete

<img width="1572" height="260" alt="image" src="https://github.com/user-attachments/assets/dcfacc80-041d-4493-9653-e921ea482df2" />

---

# **PHASE 3: Create Azure SQL Database**

## **Step 5: Create SQL Database**

1. Search for **"SQL databases"**
2. Click **"+ Create"**

### **Basics Tab**:
- **Subscription**: Your subscription
- **Resource group**: `RG-TechStore-Prod`
- **Database name**: `sqldb-employeedirectory`
- **Server**: Click **"Create new"**
  - **Server name**: `sqlserver-techstore` (must be globally unique)
  - **Location**: `East US`
  - **Authentication method**: `Use SQL authentication`
  - **Server admin login**: `sqladmin`
  - **Password**: `TechStore@SQL2024!`
  - **Confirm password**: Re-enter password
  - Click **"OK"**

<img width="742" height="743" alt="image" src="https://github.com/user-attachments/assets/82b5eb50-d341-496d-a754-28f418eb062b" />

- **Want to use SQL elastic pool?**: `No`
- **Workload environment**: `Development`
- **Compute + storage**: Click **"Configure database"**
  - Select **"Basic"** (5 DTUs, 2GB storage) - Cost effective for testing
  - Click **"Apply"**

<img width="762" height="805" alt="image" src="https://github.com/user-attachments/assets/5e5f1244-cb80-40e7-b742-854257a9adff" />

### **Networking Tab**:
- **Connectivity method**: `Public endpoint`
- **Firewall rules**:
  - **Allow Azure services and resources to access this server**: `Yes`
  - **Add current client IP address**: `Yes`

<img width="762" height="714" alt="image" src="https://github.com/user-attachments/assets/77c721ce-988f-410e-96e0-9d58f95175ac" />

### **Security Tab**: Leave defaults

### **Additional settings Tab**:
- **Use existing data**: `Sample` (this will create AdventureWorksLT sample database)
- **Database collation**: Leave default

3. Click **"Review + Create"** → **"Create"**
4. **Wait 3-5 minutes** for deployment

---

## **Step 6: Configure SQL Database Firewall**

1. Go to your SQL Server resource: `sqlserver-techstore-[unique-number]`
2. Click **"Networking"** (under Security)
3. Under **Firewall rules**, add your Web Server's public IP:
   - Go to your VM → Copy the **Public IP address**
   - Back to SQL Server Networking
   - Click **"+ Add a firewall rule"**
     - **Rule name**: `WebServer-VM`
     - **Start IP**: Paste VM's public IP
     - **End IP**: Same IP
   - Click **"Save"**

<img width="1686" height="856" alt="image" src="https://github.com/user-attachments/assets/351691c0-ed94-4e62-b898-dcd9b65b4d0a" />

---

# **PHASE 4: Configure Windows Server & IIS**

## **Step 7: Connect to Windows Server VM**

1. Go to **Virtual machines** → **VM-WebServer-01**
2. Click **"Connect"** → **"RDP"**
3. Click **"Download RDP File"**
4. Open the RDP file
5. Enter credentials:
   - **Username**: `azureadmin`
   - **Password**: `TechStore@2024!`
6. Click **"Yes"** to accept certificate warning

---

## **Step 8: Initial Server Configuration**

Once logged into the VM:

1. **Server Manager** should open automatically
2. Click **"Local Server"** in the left pane
3. Configure **IE Enhanced Security Configuration**:
   - Click **"On"** next to IE Enhanced Security Configuration
   - Set both Administrators and Users to **"Off"**
   - Click **"OK"**

---

## **Step 9: Install IIS and ASP.NET**

1. In **Server Manager**, click **"Add roles and features"**
2. Click **"Next"** three times until **"Server Roles"**
3. Check **"Web Server (IIS)"**
4. Click **"Add Features"** in the popup
5. Click **"Next"** until you reach **"Role Services"**
6. Expand **"Web Server"** → **"Application Development"**
7. Check these boxes:
   - ✅ **ASP.NET 4.8**
   - ✅ **.NET Extensibility 4.8**
   - ✅ **ASP**
   - ✅ **ISAPI Extensions**
   - ✅ **ISAPI Filters**
8. Click **"Add Features"** if prompted
9. Also check under **"Common HTTP Features"**:
   - ✅ **Default Document**
   - ✅ **Directory Browsing**
   - ✅ **HTTP Errors**
   - ✅ **Static Content**
10. Under **"Management Tools"**:
    - ✅ **IIS Management Console**
11. Click **"Next"** → **"Install"**
12. **Wait for installation** (5-10 minutes)
13. Click **"Close"**

<img width="864" height="605" alt="image" src="https://github.com/user-attachments/assets/7401c31c-2867-4d28-b2ca-3119adb3ba92" />

---

## **Step 10: Verify IIS Installation**

1. Open **Internet Explorer** on the VM
2. Navigate to: `http://localhost`
3. You should see the default IIS welcome page

<img width="1115" height="280" alt="image" src="https://github.com/user-attachments/assets/05ed096c-e798-4658-aee4-07c759b31f30" />

---

# **PHASE 5: Create and Deploy Web Application**

## **Step 11: Install SQL Server Management Studio (SSMS)**

1. On the VM, open **Internet Explorer**
2. Go to: `https://aka.ms/ssmsfullsetup`
3. Download and install **SSMS**
4. Run the installer and follow prompts (15-20 minutes)
5. Restart the server if prompted

---

## **Step 12: Test Database Connection**

1. Open **SQL Server Management Studio**
2. Connect to:
   - **Server name**: `sqlserver-techstore-[your-unique-number].database.windows.net`
   - **Authentication**: `SQL Server Authentication`
   - **Login**: `sqladmin`
   - **Password**: `TechStore@SQL2024!`
3. Click **"Connect"**
4. Expand **Databases** → you should see **sqldb-employeedirectory**

<img width="637" height="627" alt="image" src="https://github.com/user-attachments/assets/541c9f99-c4c5-4454-a578-b4f4d0aa7bd2" />

<img width="312" height="483" alt="image" src="https://github.com/user-attachments/assets/d385c66e-3919-42e0-afb4-a7c05bdca853" />

---

## **Step 13: Create Employee Table**

1. In **SSMS**, right-click on **sqldb-employeedirectory** → **"New Query"**
2. Paste and execute this SQL:

```sql
-- Create Employees Table
CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY IDENTITY(1,1),
    FirstName NVARCHAR(50) NOT NULL,
    LastName NVARCHAR(50) NOT NULL,
    Email NVARCHAR(100),
    Department NVARCHAR(50),
    Position NVARCHAR(50),
    HireDate DATE,
    CreatedDate DATETIME DEFAULT GETDATE()
);

-- Insert Sample Data
INSERT INTO Employees (FirstName, LastName, Email, Department, Position, HireDate)
VALUES 
    ('John', 'Smith', 'john.smith@techstore.com', 'IT', 'Senior Developer', '2020-01-15'),
    ('Sarah', 'Johnson', 'sarah.johnson@techstore.com', 'HR', 'HR Manager', '2019-03-22'),
    ('Michael', 'Brown', 'michael.brown@techstore.com', 'Sales', 'Sales Director', '2018-06-10'),
    ('Emily', 'Davis', 'emily.davis@techstore.com', 'IT', 'System Administrator', '2021-09-05'),
    ('David', 'Wilson', 'david.wilson@techstore.com', 'Marketing', 'Marketing Specialist', '2022-02-14');

-- Verify data
SELECT * FROM Employees;
```

3. Click **"Execute"** or press **F5**
4. Verify 5 employees are displayed

<img width="1152" height="606" alt="image" src="https://github.com/user-attachments/assets/3229d192-48fb-47a9-9187-a04c610749fd" />

---

## **Step 14: Create ASP.NET Web Application**

1. On the VM, open **Notepad**
2. Create the web application files:

### **File 1: Default.aspx**

Create: `C:\inetpub\wwwroot\Default.aspx`

```asp
<%@ Page Language="C#" AutoEventWireup="true" CodeFile="Default.aspx.cs" Inherits="_Default" %>

<!DOCTYPE html>
<html>
<head>
    <title>TechStore Employee Directory</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 20px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
        }
        .container {
            max-width: 1200px;
            margin: 0 auto;
            background: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.2);
        }
        h1 {
            color: #333;
            text-align: center;
            margin-bottom: 10px;
        }
        .subtitle {
            text-align: center;
            color: #666;
            margin-bottom: 30px;
        }
        .form-section {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 5px;
            margin-bottom: 30px;
        }
        .form-group {
            margin-bottom: 15px;
        }
        label {
            display: inline-block;
            width: 120px;
            font-weight: bold;
            color: #555;
        }
        input[type="text"], input[type="date"], select {
            width: 300px;
            padding: 8px;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 14px;
        }
        .btn {
            background: #667eea;
            color: white;
            padding: 10px 30px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
            margin-right: 10px;
        }
        .btn:hover {
            background: #5568d3;
        }
        .btn-secondary {
            background: #6c757d;
        }
        .btn-secondary:hover {
            background: #5a6268;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
        }
        th {
            background: #667eea;
            color: white;
            padding: 12px;
            text-align: left;
        }
        td {
            padding: 10px;
            border-bottom: 1px solid #ddd;
        }
        tr:hover {
            background: #f5f5f5;
        }
        .status {
            padding: 10px;
            margin: 20px 0;
            border-radius: 5px;
        }
        .success {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }
        .info {
            background: #d1ecf1;
            color: #0c5460;
            border: 1px solid #bee5eb;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🏢 TechStore Employee Directory</h1>
        <p class="subtitle">Azure Cloud-Based Employee Management System</p>
        
        <form id="form1" runat="server">
            <div class="form-section">
                <h2>Add New Employee</h2>
                <div class="form-group">
                    <label>First Name:</label>
                    <asp:TextBox ID="txtFirstName" runat="server"></asp:TextBox>
                </div>
                <div class="form-group">
                    <label>Last Name:</label>
                    <asp:TextBox ID="txtLastName" runat="server"></asp:TextBox>
                </div>
                <div class="form-group">
                    <label>Email:</label>
                    <asp:TextBox ID="txtEmail" runat="server"></asp:TextBox>
                </div>
                <div class="form-group">
                    <label>Department:</label>
                    <asp:DropDownList ID="ddlDepartment" runat="server">
                        <asp:ListItem Value="">Select Department</asp:ListItem>
                        <asp:ListItem Value="IT">IT</asp:ListItem>
                        <asp:ListItem Value="HR">HR</asp:ListItem>
                        <asp:ListItem Value="Sales">Sales</asp:ListItem>
                        <asp:ListItem Value="Marketing">Marketing</asp:ListItem>
                        <asp:ListItem Value="Finance">Finance</asp:ListItem>
                    </asp:DropDownList>
                </div>
                <div class="form-group">
                    <label>Position:</label>
                    <asp:TextBox ID="txtPosition" runat="server"></asp:TextBox>
                </div>
                <div class="form-group">
                    <label>Hire Date:</label>
                    <asp:TextBox ID="txtHireDate" runat="server" TextMode="Date"></asp:TextBox>
                </div>
                <div class="form-group">
                    <label>&nbsp;</label>
                    <asp:Button ID="btnAdd" runat="server" Text="Add Employee" CssClass="btn" OnClick="btnAdd_Click" />
                    <asp:Button ID="btnRefresh" runat="server" Text="Refresh List" CssClass="btn btn-secondary" OnClick="btnRefresh_Click" />
                </div>
            </div>

            <asp:Label ID="lblMessage" runat="server" CssClass="status"></asp:Label>

            <h2>Current Employees</h2>
            <asp:GridView ID="gvEmployees" runat="server" AutoGenerateColumns="False" CssClass="table">
                <Columns>
                    <asp:BoundField DataField="EmployeeID" HeaderText="ID" />
                    <asp:BoundField DataField="FirstName" HeaderText="First Name" />
                    <asp:BoundField DataField="LastName" HeaderText="Last Name" />
                    <asp:BoundField DataField="Email" HeaderText="Email" />
                    <asp:BoundField DataField="Department" HeaderText="Department" />
                    <asp:BoundField DataField="Position" HeaderText="Position" />
                    <asp:BoundField DataField="HireDate" HeaderText="Hire Date" DataFormatString="{0:MM/dd/yyyy}" />
                </Columns>
            </asp:GridView>
        </form>

        <div class="status info" style="margin-top: 30px;">
            <strong>📊 System Information:</strong><br/>
            Server: Windows Server 2022 on Azure VM<br/>
            Database: Azure SQL Database<br/>
            Technology: ASP.NET on IIS
        </div>
    </div>
</body>
</html>
```

### **File 2: Default.aspx.cs**

Create: `C:\inetpub\wwwroot\Default.aspx.cs`

```csharp
using System;
using System.Data;
using System.Data.SqlClient;
using System.Web.UI;

public partial class _Default : System.Web.UI.Page
{
    // REPLACE WITH YOUR SQL SERVER NAME
    private string connectionString = "Server=sqlserver-techstore-XXXXX.database.windows.net;Database=sqldb-employeedirectory;User Id=sqladmin;Password=TechStore@SQL2024!;";

    protected void Page_Load(object sender, EventArgs e)
    {
        if (!IsPostBack)
        {
            LoadEmployees();
        }
    }

    private void LoadEmployees()
    {
        try
        {
            using (SqlConnection conn = new SqlConnection(connectionString))
            {
                string query = "SELECT EmployeeID, FirstName, LastName, Email, Department, Position, HireDate FROM Employees ORDER BY EmployeeID DESC";
                SqlDataAdapter adapter = new SqlDataAdapter(query, conn);
                DataTable dt = new DataTable();
                adapter.Fill(dt);
                gvEmployees.DataSource = dt;
                gvEmployees.DataBind();
            }
        }
        catch (Exception ex)
        {
            lblMessage.Text = "Error loading employees: " + ex.Message;
            lblMessage.CssClass = "status error";
        }
    }

    protected void btnAdd_Click(object sender, EventArgs e)
    {
        try
        {
            using (SqlConnection conn = new SqlConnection(connectionString))
            {
                string query = "INSERT INTO Employees (FirstName, LastName, Email, Department, Position, HireDate) VALUES (@FirstName, @LastName, @Email, @Department, @Position, @HireDate)";
                SqlCommand cmd = new SqlCommand(query, conn);
                cmd.Parameters.AddWithValue("@FirstName", txtFirstName.Text);
                cmd.Parameters.AddWithValue("@LastName", txtLastName.Text);
                cmd.Parameters.AddWithValue("@Email", txtEmail.Text);
                cmd.Parameters.AddWithValue("@Department", ddlDepartment.SelectedValue);
                cmd.Parameters.AddWithValue("@Position", txtPosition.Text);
                cmd.Parameters.AddWithValue("@HireDate", txtHireDate.Text);

                conn.Open();
                cmd.ExecuteNonQuery();
                conn.Close();

                lblMessage.Text = "✅ Employee added successfully!";
                lblMessage.CssClass = "status success";
                
                ClearForm();
                LoadEmployees();
            }
        }
        catch (Exception ex)
        {
            lblMessage.Text = "❌ Error: " + ex.Message;
            lblMessage.CssClass = "status error";
        }
    }

    protected void btnRefresh_Click(object sender, EventArgs e)
    {
        LoadEmployees();
        lblMessage.Text = "✅ Employee list refreshed!";
        lblMessage.CssClass = "status info";
    }

    private void ClearForm()
    {
        txtFirstName.Text = "";
        txtLastName.Text = "";
        txtEmail.Text = "";
        ddlDepartment.SelectedIndex = 0;
        txtPosition.Text = "";
        txtHireDate.Text = "";
    }
}
```

3. **IMPORTANT**: In `Default.aspx.cs`, replace `sqlserver-techstore-XXXXX` with your actual SQL server name

<img width="425" height="363" alt="image" src="https://github.com/user-attachments/assets/2579df86-08ff-45d7-854f-facb3bf11bd2" />

---

## **Step 15: Configure IIS for ASP.NET**

1. Open **IIS Manager** (Start → type "IIS")
2. Expand server name → **Application Pools**
3. Right-click **DefaultAppPool** → **Basic Settings**
4. Set **.NET CLR version** to **.NET CLR Version v4.0.30319**
5. Click **OK**

<img width="1422" height="553" alt="image" src="https://github.com/user-attachments/assets/7d5418f6-3486-42f6-9607-1b1ab084f5e0" />

6. Right-click **DefaultAppPool** → **Advanced Settings**
7. Set **Enable 32-Bit Applications** to **False**
8. Click **OK**
9. Click **Application Pools** → Select **DefaultAppPool** → Click **Recycle** on the right

<img width="1180" height="541" alt="image" src="https://github.com/user-attachments/assets/daa79a36-8104-4c89-b0ab-e4a2a1c3f68c" />

---

## **Step 16: Set Folder Permissions**

1. Open **File Explorer**
2. Navigate to `C:\inetpub\wwwroot`
3. Right-click **wwwroot** folder → **Properties**
4. Go to **Security** tab
5. Click **Edit** → **Add**
6. Type: `IIS_IUSRS`
7. Click **Check Names** → **OK**
8. Check **Modify** and **Write** permissions
9. Click **Apply** → **OK**

---

# **PHASE 6: Testing and Validation**

## **Step 17: Test Locally on the VM**

1. On the VM, open **Internet Explorer**
2. Navigate to: `http://localhost/Default.aspx`
3. Test the application:
   - Fill out the employee form
   - Click **"Add Employee"**
   - Verify the new employee appears in the grid

---

## **Step 18: Test from Your Local Computer**

1. Get the VM's public IP:
   - Azure Portal → **VM-WebServer-01** → Copy **Public IP address**
2. On **your local computer**, open a browser
3. Navigate to: `http://[VM-PUBLIC-IP]/Default.aspx`
4. You should see the Employee Directory application
5. Add a test employee and verify it works

<img width="1577" height="876" alt="image" src="https://github.com/user-attachments/assets/cfdc4a8c-3178-4cfa-bbe4-96ffa2f3f430" />

---

# **PHASE 7: Monitoring and Management**

## **Step 20: Configure Azure Monitoring**

### **Enable VM Insights**:
1. Go to **VM-WebServer-01** in Azure Portal
2. Click **Insights** under Monitoring
3. Click **Enable**
4. Wait for deployment

<img width="1376" height="652" alt="image" src="https://github.com/user-attachments/assets/b3eadf8e-eceb-401e-8268-7ab8f3fa0fac" />

<img width="1827" height="851" alt="image" src="https://github.com/user-attachments/assets/83938f59-9b0f-4c6f-a5a5-16b370b047fd" />

### **View SQL Database Metrics**:
1. Go to your **SQL Database** resource
2. Click **Metrics** under Monitoring
3. Add metric: **DTU percentage**
4. Add metric: **Database size**

<img width="1888" height="735" alt="image" src="https://github.com/user-attachments/assets/fc7eb01d-9323-46a0-9c40-c91cedc93a54" />

---

## **Step 21: Configure Auto-Shutdown (Cost Optimization)**

1. Go to **VM-WebServer-01**
2. Click **Auto-shutdown** under Operations
3. Enable and set time (e.g., 7:00 PM in your timezone)
4. Add email for notifications
5. Click **Save**

---

# **PHASE 8: Security Hardening (Optional but Recommended)**

## **Step 22: Update NSG Rules**

1. Go to **NSG-WebServer**
2. Modify **Allow-RDP** rule:
   - Change Source from **Any** to **My IP Address** (your specific IP)
3. Click **Save**

## **Step 23: Enable SSL (HTTPS) - Optional**

For production, you would:
1. Obtain an SSL certificate
2. Bind it to IIS
3. Update NSG to only allow HTTPS (443)
4. Redirect HTTP to HTTPS

---

# **Validation Checklist**

✅ **Resource Group created**: RG-TechStore-Prod  
✅ **Virtual Network created**: VNet-TechStore  
✅ **NSG configured**: Ports 80, 443, 3389 open  
✅ **Windows Server VM deployed**: VM-WebServer-01  
✅ **Azure SQL Database created**: sqldb-employeedirectory  
✅ **IIS installed and configured**  
✅ **ASP.NET application deployed**  
✅ **Application accessible via public IP**  
✅ **Database connection working**  
✅ **Can add/view employees**  

---

# **Troubleshooting Guide**

### **Problem: Cannot connect to VM via RDP**
- Check NSG allows port 3389
- Verify VM is running
- Check your firewall isn't blocking RDP

### **Problem: Cannot access website from internet**
- Check NSG allows port 80
- Verify IIS is running (inetmgr)
- Check Windows Firewall on VM

### **Problem: Database connection fails**
- Verify SQL Server firewall rules include VM's public IP
- Check connection string has correct server name
- Test connection from SSMS first

### **Problem: Website shows error**
- Check IIS Application Pool is started
- Verify .NET 4.x is installed
- Check file permissions on wwwroot folder
- Review IIS logs: `C:\inetpub\logs\LogFiles`

---

# **Cost Estimate**

**Monthly estimate** (actual costs vary by region):
- VM (B2s): ~$30-40/month
- SQL Database (Basic): ~$5/month
- Storage: ~$2-5/month
- **Total**: ~$40-50/month

**To minimize costs:**
- Use auto-shutdown for VM
- Stop VM when not in use
- Delete resources after lab completion

---

# **Cleanup Instructions**

When you're done with the lab:

1. Go to **Resource Groups**
2. Select **RG-TechStore-Prod**
3. Click **Delete resource group**
4. Type the resource group name to confirm
5. Click **Delete**

This will remove ALL resources and stop billing.

---

# **Lab Extensions (Advanced)**

Want to go further? Try:
1. **Add Application Gateway** for load balancing
2. **Implement Azure Key Vault** for secrets
3. **Add Azure Backup** for VM and database
4. **Configure Azure Monitor alerts**
5. **Implement Azure AD authentication**
6. **Deploy via ARM templates or Bicep**
7. **Set up Azure DevOps CI/CD pipeline**

---

# **Learning Outcomes**

After completing this lab, you've learned:
- ✅ Azure resource organization (Resource Groups)
- ✅ Virtual networking in Azure
- ✅ Network security with NSGs
- ✅ Windows Server VM deployment
- ✅ Azure SQL Database creation and management
- ✅ IIS configuration and management
- ✅ ASP.NET application deployment
- ✅ Database connectivity from web applications
- ✅ Basic Azure security principles
- ✅ Cost management and optimization

---

**Congratulations! You've successfully deployed a complete web application with database in Azure!** 🎉
