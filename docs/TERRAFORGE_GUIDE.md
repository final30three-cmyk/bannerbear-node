# TerraForge - Plain English How-To Guide

> No tech jargon, just steps.

---

## What Is TerraForge?

TerraForge is a tool that lets you talk to any API (website backend) using simple text files instead of writing code. You describe what you want in a config file, and TerraForge does the rest.

Think of it like a recipe book:

- You write the recipe (a `.tf` config file)
- TerraForge reads it and shows you what it will do (**plan**)
- You say "go" and it does the work (**apply**)
- You can undo everything later (**destroy**)

---

## What You Need Before Starting

1. Windows 10 or 11 (Mac/Linux works too)
2. Python 3.10 or newer (you already have 3.13 installed)
3. PowerShell (already on your PC)
4. The `terraforge.zip` file

That's it. No Docker. No virtual machines. No tokens.

---

## Step 1: Install TerraForge (one time only)

1. Download the `terraforge.zip` file.
2. Right-click it > **Extract All** > pick your Desktop or a folder you like.
3. Open PowerShell (search "PowerShell" in the Start menu).
4. Navigate to the folder. For example, if you put it on your Desktop:

   ```powershell
   cd C:\Users\Propaa\Desktop\terraforge
   ```

5. Install it:

   ```powershell
   pip install -e .
   ```

6. Check it works:

   ```powershell
   terraforge version
   ```

   You should see: **TerraForge v1.0.0**

**Done!** You only do this once.

---

## Step 2: Try Your First Run (local files example)

This example creates some folders and files on your computer. No internet needed. Safe to try.

1. In PowerShell, go to the example folder:

   ```powershell
   cd examples\local_resources
   ```

2. Initialize (TerraForge reads the config and checks everything):

   ```powershell
   terraforge init
   ```

   You should see: *"TerraForge has been successfully initialized!"*

3. See what it will do (dry run -- nothing happens yet):

   ```powershell
   terraforge plan
   ```

   You'll see a list like:

   ```
   + local_directory.project_dir will be created
   + local_file.readme will be created
   ```

   The `+` means "will be added". Nothing has happened yet. This is just a preview.

4. Actually do it:

   ```powershell
   terraforge apply
   ```

   It will show the plan again and ask `Apply? (yes/no):`.
   Type `yes` and press Enter.

   Or skip the question with:

   ```powershell
   terraforge apply --auto
   ```

5. Check what was created:

   ```powershell
   terraforge show
   ```

   This shows all resources and their details.

6. Clean up (delete everything it created):

   ```powershell
   terraforge destroy
   ```

   Type `yes` and press Enter.

**That's it!** You just used TerraForge for the first time.

---

## Step 3: Try With a Real API (JSONPlaceholder -- free test API)

1. Go to the REST API example:

   ```powershell
   cd ..\rest_api
   ```

2. Run all three steps:

   ```powershell
   terraforge init
   terraforge plan
   terraforge apply --auto
   ```

3. Check the data it pulled:

   Look in the `data` folder that appeared. Open any `.json` file -- that's real data from the API.

4. Export everything for offline use:

   ```powershell
   terraforge export
   ```

   This creates `terraforge_export.json` with ALL the data. You can rebuild from this file without internet.

---

## Step 4: Use With Your Own API (like Astra)

1. Go to the Astra example:

   ```powershell
   cd ..\astra_api
   ```

2. Open `main.tf` in Notepad to see the config:

   ```powershell
   notepad main.tf
   ```

3. You'll see something like:

   ```hcl
   provider "rest_api" {
       base_url = "http://localhost:8000"
       api_key  = "ast_demo_key_12345"
   }

   resource "rest_api_resource" "assets" {
       endpoint = "/api/v1/assets"
       method   = "GET"
   }
   ```

   This tells TerraForge:

   - Connect to your Astra API at `localhost:8000`
   - Use your API key
   - Pull data from the `/assets` endpoint

4. Make sure your Astra API is running first, then:

   ```powershell
   terraforge init
   terraforge plan
   terraforge apply --auto
   ```

5. Your API data is now saved in the `data` folder.

---

## Step 5: Create Your Own Config for Any API

1. Create a new folder anywhere:

   ```powershell
   mkdir C:\Users\Propaa\Desktop\my-api-project
   cd C:\Users\Propaa\Desktop\my-api-project
   ```

2. Create a file called `main.tf` (use Notepad):

   ```powershell
   notepad main.tf
   ```

3. Paste this template and change the values:

   ```hcl
   # ---- PROVIDER: Where is the API? ----
   provider "rest_api" {
       base_url = "https://your-api-url-here.com"
       api_key  = "your-api-key-here"
   }

   # ---- RESOURCE: What do you want from it? ----
   resource "rest_api_resource" "my_data" {
       endpoint = "/api/whatever-endpoint"
       method   = "GET"
   }
   ```

4. Save the file, then run:

   ```powershell
   terraforge init
   terraforge plan
   terraforge apply --auto
   ```

That's it. Change the URL, key, and endpoint to match any API.

---

## Handy Commands Cheat Sheet

| Command | What It Does |
|---|---|
| `terraforge init` | Set up workspace, check connections |
| `terraforge plan` | Preview what will happen (safe, no changes) |
| `terraforge apply` | Do the work (asks for confirmation) |
| `terraforge apply --auto` | Do the work (no questions asked) |
| `terraforge show` | See current state of all resources |
| `terraforge destroy` | Undo everything / clean up |
| `terraforge doctor` | Check if everything is working properly |
| `terraforge export` | Save all data for offline use |
| `terraforge state list` | List all managed resources |
| `terraforge version` | Show version number |

### API Key Management

| Command | What It Does |
|---|---|
| `terraforge key set rest_api YOUR_KEY_HERE` | Save an API key |
| `terraforge key list` | See saved keys |
| `terraforge key remove rest_api` | Delete a saved key |

---

## If Something Goes Wrong

1. **Run the doctor:**

   ```powershell
   terraforge doctor
   ```

   It checks Python, packages, config files, state, network, and tells you exactly what's wrong.

2. **Common fixes:**

   | Error | Fix |
   |---|---|
   | "No .tf files found" | You're in the wrong folder. `cd` to the folder that has your `main.tf` file. |
   | "Connection refused" | The API isn't running. Start it first. |
   | "Invalid API Key" | Check your `api_key` in `main.tf`. |
   | "Parse error" | There's a typo in your `.tf` file. Check brackets `{}` and quotes `""`. |

3. **Check the `logs` folder** for detailed request/response logs.

---

## What the Folders Mean

| File / Folder | Purpose |
|---|---|
| `main.tf` | Your config file (the recipe) |
| `terraforge.tfstate` | State file (tracks what was created) |
| `data/` | Collected API data (JSON files) |
| `logs/` | Detailed logs of every action |
| `output/` | Files created by the local provider |

---

## Tips

- Always run `plan` before `apply` to see what will happen.
- Use `export` to save everything -- you can rebuild without the API later.
- The `data/` folder has all your API responses as JSON files.
- You can have multiple resources in one `main.tf` file.
- Use `destroy` to clean up when you're done experimenting.
- The `--auto` flag skips confirmation (good for automation).
