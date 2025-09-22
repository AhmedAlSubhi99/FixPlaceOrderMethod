
# 📦 PlaceOrder Method – Documentation
## 📖 Overview

The PlaceOrder method is a core part of the e-commerce ordering system.
It ensures that customer orders are validated, stock is updated correctly, and all changes are safely stored in the database.

## ⚠️ Issues in the Original Implementation

Repeated Database Calls – each product is fetched twice.

Multiple Small Updates – one query per item (slow for large orders).

No Transaction – risk of partial data if an error occurs.

No Concurrency Control – risk of overselling when multiple users order at the same time.

No Async – not scalable under high load.

## ✅ Improvements Applied

Dictionary Caching – fetch all products once, reuse them.

TransactionScope – guarantees all-or-nothing (Commit or Rollback).

RowVersion (Optimistic Concurrency) – prevents overselling when multiple users update stock simultaneously.

Bulk Operations – batch insert/update for better performance.

Async/Await – improves scalability and responsiveness.

## 🔄 Commit vs Rollback

Commit: Confirms and saves all changes permanently if all steps succeed.

Rollback: Cancels all changes if any step fails, keeping the database consistent.

┌─────────────────────────────┐
│   Begin Transaction         │
├─────────────────────────────┤
│ 1. Create Order             │
│ 2. Deduct Stock             │
│ 3. Insert OrderProducts     │
│ 4. Update Total Amount      │
├─────────────────────────────┤
│ If ALL succeed → Commit ✅  │
│ If ANY fail → Rollback ❌   │
└─────────────────────────────┘

## 🛠️ Final Optimized Code (C# / EF Core)
public async Task PlaceOrderAsync(List<OrderItemDTO> items, int uid)
{
    using (var scope = new TransactionScope(TransactionScopeAsyncFlowOption.Enabled))
    {
        try
        {
            // 1. Fetch all needed products once
            var productNames = items.Select(i => i.ProductName).ToList();
            var products = await _productService.GetProductsByNamesAsync(productNames);
            var productDict = products.ToDictionary(p => p.Name, p => p);

            // 2. Validate items
            foreach (var item in items)
            {
                if (!productDict.TryGetValue(item.ProductName, out var product))
                    throw new Exception($"{item.ProductName} not found");

                if (product.Stock < item.Quantity)
                    throw new Exception($"{item.ProductName} is out of stock");
            }

            // 3. Create order
            var order = new Order { UID = uid, OrderDate = DateTime.Now, TotalAmount = 0 };
            await AddOrderAsync(order);

            // Prepare bulk lists
            var orderProductsList = new List<OrderProducts>();
            decimal totalOrderPrice = 0;

            // 4. Process each item
            foreach (var item in items)
            {
                var product = productDict[item.ProductName];
                var lineTotal = item.Quantity * product.Price;
                totalOrderPrice += lineTotal;
                product.Stock -= item.Quantity;

                orderProductsList.Add(new OrderProducts
                {
                    OID = order.OID,
                    PID = product.PID,
                    Quantity = item.Quantity
                });
            }

            // 5. Bulk insert and update
            await _orderProductsService.AddRangeAsync(orderProductsList);
            await _productService.UpdateRangeAsync(productDict.Values.ToList());

            // 6. Update order total
            order.TotalAmount = totalOrderPrice;
            await UpdateOrderAsync(order);

            // 7. Commit transaction
            scope.Complete();
        }
        catch (DbUpdateConcurrencyException ex)
        {
            throw new Exception("Concurrency conflict: stock has changed, please try again.", ex);
        }
        catch
        {
            // Rollback happens automatically if Commit not called
            throw;
        }
    }
}
