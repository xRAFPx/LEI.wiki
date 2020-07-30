O componente App é o componente inicial que utiliza
<Navbar history={this.props.history}/>
##       <h1>COVID-19</h1>
      <Covid/>

On lines 6 to 9, we inserted a constructor, that initializes the default state.
On lines 11 to 16, we inserted the method callAPI() that will fetch the data from the API and store the response on this.state.apiResponse.
On lines 18 to 20, we inserted a react lifecycle method called componentDidMount(), that will execute the callAPI() method after the component mounts.
Last, on line 29, I used the <;p> tag to display a paragraph on our client page, with the text that we retrieved from the API.