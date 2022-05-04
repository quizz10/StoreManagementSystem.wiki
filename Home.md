Todo-sida

**Kolla upp role hierarchy** : https://stackoverflow.com/questions/59648314/antmatchers-allow-admin-all-routes-while-other-roles-are-restricted

@Bean
public RoleHierarchy roleHierarchy() {
    RoleHierarchyImpl hierarchy = new RoleHierarchyImpl();
    hierarchy.setHierarchy("ROLE_ADMIN > ROLE_CUSTOMER");
    return hierarchy;
}

**Ta bort AuthController?**