# Personal-Finance-Planner
class BudgetTracker:
    def __init__(self):
        self.income = 0
        self.expenses = {}

    def add_income(self, amount):
        self.income += amount

    def add_expense(self, category, amount):
        if category in self.expenses:
            self.expenses[category] += amount
        else:
            self.expenses[category] = amount

    def get_balance(self):
        total_expenses = sum(self.expenses.values())
        return self.income - total_expenses

tracker = BudgetTracker()
tracker.add_income(1000)
tracker.add_expense("Rent", 500)
print(tracker.get_balance())
