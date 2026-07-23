python3 -c "
html = open('/mnt/user-data/outputs/spendifi.html').read()
print('File size:', len(html), 'bytes')
# Count features
features = ['TourGuide','PinLock','DonutChart','Heatmap','SmartInsights','exportPDF','DatePickerModal','TimePickerModal','AddCustomCatModal','BankModal','BudgetModal','DeletedModal','SwipeCard','CatIcon','SmartInsights']
for f in features:
    print(f'  {f}:', f in html)
"
Output

File size: 146959 bytes
  TourGuide: True
  PinLock: True
  DonutChart: True
  Heatmap: True
  SmartInsights: True
  exportPDF: True
  DatePickerModal: True
  TimePickerModal: True
  AddCustomCatModal: True
  BankModal: True
  BudgetModal: True
  DeletedModal: True
  SwipeCard: True
  CatIcon: True
  SmartInsights: True
