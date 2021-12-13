Welcome to the AspMvcAuthentication wiki!
`        private void ApplyCommonConfigurations(ModelBuilder modelBuilder)
        {
            var entityTypes = modelBuilder.Model.GetEntityTypes();

            foreach (var entityType in entityTypes)
            {
                var property = entityType.FindProperty(nameof(ITenancy.TenantId));
                if (property != null && property.ClrType == typeof(string))
                {
                    var paramExpr = Expression.Parameter(entityType.ClrType, "p");
                    var propertyExpr = Expression.Property(paramExpr, property.PropertyInfo);
                    var filter = Expression.Lambda(Expression.Equal(propertyExpr,
                        Expression.Constant(_currentUserContext.TenantId)), paramExpr);

                    modelBuilder.Entity(entityType.ClrType).HasQueryFilter(filter);
                }
            }
        }
`
