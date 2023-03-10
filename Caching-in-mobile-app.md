

Caching in Mobile application implemented with SharedPrefereces.

To use SharedPreferences was created SharedPrefManager class that has a Context in the constructor.

This class contains next methods:

    public void saveUser(User user) {}
    public boolean isLoggedIn() {}
    public void saveEmployeeId(Long id) {}
    public void saveEmployeeName(String name) {}
    public Long getEmployeeId() {}
    public String getEmployeeName() {}
    public void saveItemId(Long id) {}
    public void saveItemName(String itemName) {}
    public void saveItemBarcode(String barcode) {}
    public Long getItemId() {}
    public String getItemName() {}
    public String getItemBarcode() {}
    public User getUser() {}
    public void clear() {}

Is used in Login Activity to save a user. In RetrofilClient Interceptor to get the user. In Linking activity to save and get data that user clicked in RecyclerViews. Then this data is using in Call to Backend.
