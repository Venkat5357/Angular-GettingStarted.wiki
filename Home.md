import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { UserInfo } from './user.model';
import { Observable } from 'rxjs/Observable';
import { DataproviderService } from '../dataprovider.service';

@Injectable()
export class UserService {
  public customer: CustomerDetails;
  public testNumbers: TestNumber;
  constructor(private http: HttpClient, datastorage: DataproviderService) {
    this.getCustomerDetails().subscribe((response: CustomerDetails) => {
      this.customer = response;
      datastorage.appStore.set('customerData', <CustomerDetails>this.customer);
    });

    this.getTestNumbers().subscribe((response: TestNumber) => {
      this.testNumbers = response;
      datastorage.appStore.set('testNumbers', <TestNumber>this.testNumbers);
    });
  }

  getCustomerDetails(): Observable<CustomerDetails> {
    if (this.customer) {
      console.log('in user info cache.....');
      return Observable.of(this.customer);
    } else {
      console.log('getting user data from database....');
      return this.http.get<CustomerDetails>('http://localhost:3000/customer').map((response: CustomerDetails) => {
        console.log(response);
        return response;
      });
    }
  }

  getTestNumbers(): Observable<TestNumber> {
    if (this.testNumbers) {
      console.log('in testnumbers info cache.....');
      return Observable.of(this.testNumbers);
    } else {
      console.log('getting Test No from database....');
      return this.http.get<TestNumber>('http://localhost:3000/testNo').map((response: TestNumber) => {
        console.log(response);
        return response;
      });
    }
  }
}


export interface TestNumber {
  testNumbers: string[];
}
