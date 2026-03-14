Using the code in the app.xaml:
`<ResourceDictionary Source="/FactoryMonitor.UserControls;component/Resources/FactoryMonitorControls.xaml" />`

Using the code in the xaml files:
`xmlns:fm="http://junevy.github.com.fmcontrols"`

The end:
`
        <fm:TabMenu
            Grid.Row="0"
            fm:TitleHelper.Size="12"
            fm:TitleHelper.Visibility="Visible"
            fm:IconHelper.Margin="5,0,5,0"
            ItemsSource="{Binding Items}" />
`
