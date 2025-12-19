Smoke Test Suite – FacilityOps Admin

Test environment
Local Strapi admin
Browser: Chrome
User roles: Super Admin, Admin Ops

SMK-01 Admin login
Role: Super Admin
Steps
Open /admin
Enter valid credentials
Submit
Expected
Admin dashboard loads

SMK-02 Admin logout
Role: Super Admin
Steps
Click avatar
Logout
Expected
Redirected to login

SMK-03 Role based navigation
Role: Admin Ops
Steps
Login as Admin Ops
Observe left sidebar
Expected
Settings and Roles not visible

SMK-04 Restricted settings access
Role: Admin Ops
Steps
Attempt direct URL to /admin/settings
Expected
Access denied or redirected

SMK-05 Content manager access
Role: Admin Ops
Steps
Open Content Manager
Expected
Content list visible

SMK-06 Session persistence
Role: Super Admin
Steps
Login
Refresh page
Expected
Session persists

SMK-07 Role change enforcement
Role: Admin Ops
Steps
While logged in, have Super Admin change role permissions
Refresh Admin Ops session
Expected
Updated permissions applied