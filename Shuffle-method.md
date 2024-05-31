    
```csharp
    /// <summary>
    /// Shuffles the elements of the specified list using the Fisher-Yates algorithm.
    /// </summary>
    /// <typeparam name="T">The type of elements in the list.</typeparam>
    /// <param name="list">The list to be shuffled.</param>
    /// <example>
    /// <code>
    /// List<int> list = new List<int> { 1, 2, 3, 4, 5 };
    /// Shuffle(list);
    /// // The list is now shuffled, e.g., { 3, 1, 5, 2, 4 }
    /// </code>
    /// </example>
    private static void Shuffle<T>(IList<T> list)
    {
        Random random = new Random();
        int n = list.Count;

        for (int i = n - 1; i > 0; i--)
        {
            int j = random.Next(0, i + 1);

            // Swap list[i] with list[j]
            T temp = list[i];
            list[i] = list[j];
            list[j] = temp;
        }
    }
```